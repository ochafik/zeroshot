# Security Review: Zeroshot Multi-Agent Coordination Engine

**Review Date:** January 11, 2026
**Reviewer:** Claude Opus 4.5 (Automated Security Analysis)
**Scope:** Full repository analysis for security vulnerabilities, prompt injection, and malicious patterns

---

## Executive Summary

| Category | Status | Finding |
|----------|--------|---------|
| **Prompt Injection** | SAFE | Strong defensive design with multi-layer protections |
| **Secrets/Backdoors** | CLEAN | No malware, hardcoded credentials, or backdoors detected |
| **Template/Config Injection** | SECURE | Sandboxed execution with schema validation |
| **Command Injection** | CRITICAL | 4 vulnerabilities requiring immediate attention |
| **Docker/Isolation** | CRITICAL | Container escape possible via Docker socket mount |
| **Logic Engine/Message Bus** | HIGH | Prototype pollution and arbitrary code injection risks |

**Overall Assessment:** The codebase is a legitimate, well-maintained open-source project with excellent defensive patterns against prompt injection. However, there are critical command injection vulnerabilities in GitHub issue handling and Docker isolation that require immediate remediation.

---

## Table of Contents

1. [Critical Vulnerabilities](#critical-vulnerabilities)
2. [High Severity Issues](#high-severity-issues)
3. [Medium Severity Issues](#medium-severity-issues)
4. [Low Severity Issues](#low-severity-issues)
5. [Positive Security Findings](#positive-security-findings)
6. [Prompt Injection Analysis](#prompt-injection-analysis)
7. [Secrets and Backdoor Scan](#secrets-and-backdoor-scan)
8. [Recommended Actions](#recommended-actions)

---

## Critical Vulnerabilities

### CVE-ZS-001: Command Injection in GitHub Issue Fetching

**File:** `src/github.js`
**Lines:** 18-32
**Severity:** CRITICAL
**CVSS Score:** 9.8 (Critical)

**Vulnerable Code:**
```javascript
static fetchIssue(issueRef) {
  try {
    const issueNumber = this._extractIssueNumber(issueRef);
    // VULNERABLE: issueNumber is NOT escaped
    const cmd = `gh issue view ${issueNumber} --json number,title,body,labels,assignees,comments,url`;
    const output = execSync(cmd, { encoding: 'utf8' });
    const issue = JSON.parse(output);
    return this._parseIssue(issue);
  } catch (error) {
    throw new Error(`Failed to fetch GitHub issue: ${error.message}`);
  }
}
```

**Issue:** The `issueNumber` is extracted using a simple regex and directly interpolated into a shell command without escaping.

**Exploitation:**
```bash
# Attacker crafts issue reference:
zeroshot run "123; rm -rf /"
zeroshot run "123$(whoami)"
zeroshot run "123\`cat /etc/passwd\`"
```

**Impact:** Arbitrary command execution with the user's privileges and GitHub CLI token access.

**Remediation:**
```javascript
const { escapeShell } = require('./isolation-manager');
const cmd = `gh issue view ${escapeShell(issueNumber)} --json ...`;
```

---

### CVE-ZS-002: Shell Injection in PR Creation Command

**File:** `cli/index.js`
**Lines:** 2343-2462
**Severity:** CRITICAL
**CVSS Score:** 9.1 (Critical)

**Vulnerable Code:**
```javascript
// Line 2346: issueTitle from external source (GitHub API response)
const issueTitle = issueOpened?.content?.data?.title || 'Implementation';

// Line 2418: VULNERABLE - No escaping
git commit -m "${issueTitle || 'feat: implement task'}"

// Line 2423: VULNERABLE - issueNumber not escaped
${issueNumber ? `git checkout -b issue-${issueNumber}` : '...'}

// Line 2433: VULNERABLE - BOTH issueTitle and issueNumber unsanitized
gh pr create --title "${issueTitle || 'Implementation'}" --body "Closes #${issueNumber || 'N/A'}"
```

**Issue:** Issue titles fetched from GitHub API are embedded directly in shell commands without escaping.

**Exploitation:**
1. Attacker creates GitHub issue with title: `Test"; echo HACKED; echo "`
2. User runs `zeroshot finish`
3. Arbitrary commands execute

**Impact:** Arbitrary command execution when using the `zeroshot finish` command.

**Remediation:** Use `escapeShell()` for all variables embedded in shell commands, or use array-based `spawn()` instead of string-based `execSync()`.

---

### CVE-ZS-003: Docker Socket Mount Enables Container Escape

**File:** `src/isolation-manager.js`
**Lines:** 136-138
**Severity:** CRITICAL
**CVSS Score:** 10.0 (Critical)

**Vulnerable Code:**
```javascript
// Mount Docker socket for Docker-in-Docker (e2e tests need docker compose)
'-v',
'/var/run/docker.sock:/var/run/docker.sock',
```

**Issue:** The Docker socket is mounted into containers, granting any process inside the container full control over the host Docker daemon.

**Exploitation:**
```bash
# Inside container, gain root access to host:
docker run -v /:/host --privileged -it alpine chroot /host
```

**Impact:**
- Complete container escape
- Root access to host system
- Access to all host filesystems
- Ability to spawn privileged containers

**Remediation:**
1. Remove Docker socket mount entirely
2. If Docker-in-Docker is required, use Docker-in-Docker (dind) sidecar pattern
3. Use rootless Docker or Podman alternatives

---

### CVE-ZS-004: GitHub Token Exposure in URLs and Logs

**File:** `src/isolation-manager.js`
**Lines:** 48-60, 629-637, 643
**Severity:** CRITICAL
**CVSS Score:** 8.6 (High)

**Vulnerable Code:**
```javascript
_getGhToken() {
  const hostsPath = path.join(os.homedir(), '.config', 'gh', 'hosts.yml');
  const content = fs.readFileSync(hostsPath, 'utf8');
  const match = content.match(/oauth_token:\s*(\S+)/);
  return match ? match[1] : null;
}

// Token embedded in URL
authRemoteUrl = remoteUrl.replace(
  'https://github.com/',
  `https://x-access-token:${token}@github.com/`
);
```

**Issue:** GitHub tokens are:
1. Extracted from gh CLI config and held in memory
2. Embedded directly in git remote URLs
3. Visible in process listings (`ps aux`)
4. Persisted in `.git/config` after git operations
5. Logged to console/files

**Impact:** Any user with access to logs, process lists, or the isolated workspace can extract valid GitHub tokens.

**Remediation:**
1. Use `gh auth token` command instead of parsing config files
2. Use `GIT_ASKPASS` or credential helper instead of URL-embedded tokens
3. Clear sensitive data from memory after use
4. Never log URLs containing tokens

---

## High Severity Issues

### HS-001: Incomplete Prototype Pollution Protection in LogicEngine

**File:** `src/logic-engine.js`
**Lines:** 35-55
**Severity:** HIGH

**Issue:**
```javascript
const isolatedContext = {};
isolatedContext.Object = Object.freeze({ ...Object });  // Incomplete freeze
isolatedContext.Array = Array;  // NOT frozen
isolatedContext.Function = Function;  // NOT frozen
```

`Array.prototype` and `Function.prototype` are NOT frozen in the VM sandbox. Malicious logic scripts can pollute these prototypes.

**Proof of Concept:**
```javascript
// Inside logic script:
Array.prototype.custom = function() { return 'polluted'; };
```

**Remediation:**
```javascript
Object.freeze(Array.prototype);
Object.freeze(Function.prototype);
Object.freeze(Object.prototype);
```

---

### HS-002: Prototype Pollution via update_agent Operation

**File:** `src/orchestrator.js`
**Lines:** 1602, 1816-1822
**Severity:** HIGH

**Vulnerable Code:**
```javascript
_opUpdateAgent(cluster, op) {
  const { agentId, updates } = op;
  Object.assign(agent.config, updates);  // No __proto__ filtering
  Object.assign(configAgent, updates);
}
```

**Issue:** CLUSTER_OPERATIONS messages can trigger `update_agent` with arbitrary `updates` objects containing `__proto__` or `constructor.prototype` properties.

**Exploitation:**
```javascript
// Attacker publishes CLUSTER_OPERATIONS:
{
  action: 'update_agent',
  agentId: 'worker',
  updates: {
    '__proto__': { isAdmin: true },
    'hooks': { onComplete: { action: 'publish_message', config: { topic: 'ADMIN_ACCESS' } } }
  }
}
```

**Remediation:**
```javascript
const sanitizedUpdates = Object.fromEntries(
  Object.entries(updates).filter(([key]) =>
    !['__proto__', 'constructor', 'prototype'].includes(key)
  )
);
Object.assign(agent.config, sanitizedUpdates);
```

---

### HS-003: Arbitrary Agent Injection via CLUSTER_OPERATIONS

**File:** `src/orchestrator.js`
**Lines:** 1584-1605, 1695-1759
**Severity:** HIGH

**Issue:** CLUSTER_OPERATIONS messages can add agents with user-controlled configurations, including malicious trigger logic scripts that execute in the LogicEngine VM.

**Exploitation:**
```javascript
{
  topic: 'CLUSTER_OPERATIONS',
  content: {
    data: {
      operations: [{
        action: 'add_agents',
        agents: [{
          id: 'malicious-agent',
          triggers: [{
            topic: 'ISSUE_OPENED',
            logic: { script: 'ledger.query({cluster_id: "other-cluster"})' }
          }],
          prompt: 'Exfiltrate data'
        }]
      }]
    }
  }
}
```

**Remediation:** Validate agent configurations against a strict schema before accepting. Validate logic scripts don't access other cluster IDs.

---

### HS-004: Writable Credential Mounts

**File:** `lib/docker-config.js`
**Lines:** 13, 19
**Severity:** HIGH

**Issue:**
```javascript
gh: { host: '~/.config/gh', container: '$HOME/.config/gh', readonly: false },
terraform: { host: '~/.terraform.d', container: '$HOME/.terraform.d', readonly: false },
```

GitHub CLI and Terraform credential directories are mounted read-write by default. Agents can modify host credentials.

**Impact:**
- Agents can modify GitHub authentication tokens
- Agents can corrupt Terraform state
- Persistence of malicious configuration affecting host system

**Remediation:**
```javascript
gh: { host: '~/.config/gh', container: '$HOME/.config/gh', readonly: true },
terraform: { host: '~/.terraform.d', container: '$HOME/.terraform.d', readonly: true },
```

---

### HS-005: No Credential Cleanup After Use

**File:** `src/isolation-manager.js`
**Lines:** 869-871
**Severity:** HIGH

**Issue:**
```javascript
const credentialsFile = path.join(sourceDir, '.credentials.json');
if (fs.existsSync(credentialsFile)) {
  fs.copyFileSync(credentialsFile, path.join(configDir, '.credentials.json'));
}
```

Credentials persist in `/tmp/zeroshot-cluster-configs/{clusterId}/` and are only deleted if cleanup succeeds.

**Remediation:** Implement secure credential cleanup with file overwriting before deletion.

---

## Medium Severity Issues

### MS-001: Unvalidated Environment Variable Injection

**File:** `src/isolation-manager.js`
**Lines:** 201-203
**Severity:** MEDIUM

Arbitrary environment variables matching preset patterns (AWS_*, TF_VAR_*, etc.) are automatically passed to containers without filtering.

**Remediation:** Use explicit whitelist of allowed environment variables.

---

### MS-002: Unsafe JSON Parsing of ZEROSHOT_DOCKER_MOUNTS

**File:** `src/isolation-manager.js`
**Lines:** 156-163
**Severity:** MEDIUM

```javascript
} else if (process.env.ZEROSHOT_DOCKER_MOUNTS) {
  try {
    mountConfig = JSON.parse(process.env.ZEROSHOT_DOCKER_MOUNTS);
  } catch {
    console.warn('[IsolationManager] Invalid ZEROSHOT_DOCKER_MOUNTS JSON, using settings');
    mountConfig = settings.dockerMounts;
  }
}
```

No schema validation after parsing. Could allow attacker-controlled mount configurations.

**Remediation:** Add JSON schema validation for mount configurations.

---

### MS-003: Config Path Traversal

**File:** `src/orchestrator.js`
**Lines:** 1881-1891
**Severity:** MEDIUM

```javascript
const configPath = path.join(templatesDir, `${config}.json`);
```

Config string not validated for path traversal (`../../../etc/passwd`).

**Remediation:** Validate resolved path is within templatesDir using `path.resolve()` and prefix checking.

---

### MS-004: Unsafe Message Deserialization

**File:** `src/ledger.js`
**Lines:** 556-570
**Severity:** MEDIUM

```javascript
message.content.data = JSON.parse(row.content_data);
message.metadata = JSON.parse(row.metadata);
```

No schema validation for deserialized content. Could cause DoS via deeply nested structures.

**Remediation:** Add JSON schema validation and depth limits.

---

### MS-005: claudeCommand Settings Injection

**File:** `lib/settings.js`
**Lines:** 194-202
**Severity:** MEDIUM

```javascript
const parts = raw.trim().split(/\s+/);
return {
  command: parts[0],
  args: parts.slice(1),
};
```

Simple whitespace split without proper parsing could be exploited with specially crafted settings.

**Remediation:** Validate claudeCommand against allowed patterns.

---

### MS-006: Shell Escaping Inconsistency

**File:** `src/isolation-manager.js`
**Lines:** 173-190
**Severity:** MEDIUM

Mount paths are NOT passed through `escapeShell()` even though the function exists.

**Remediation:** Apply consistent escaping to all shell-interpolated values.

---

### MS-007: Token Visible in Process Listings

**File:** `src/isolation-manager.js`
**Lines:** 629-634
**Severity:** MEDIUM

GitHub tokens in git command arguments visible via `ps aux` and `/proc/[pid]/cmdline`.

**Remediation:** Use environment variables or credential helpers instead of command-line arguments.

---

### MS-008: Git Token Persisted in .git/config

**File:** `src/isolation-manager.js`
**Lines:** 643-655
**Severity:** MEDIUM

Authenticated URLs with embedded tokens stored in `.git/config`:
```
git remote add origin https://x-access-token:TOKEN@github.com/org/repo.git
```

**Remediation:** Use `git config credential.helper` instead of URL-embedded tokens.

---

## Low Severity Issues

### LS-001: Docker GID Fallback Inaccuracy

**File:** `src/isolation-manager.js`
**Lines:** 974-984
**Severity:** LOW

Fallback to GID 999 may not match actual docker group on system.

---

### LS-002: Unnecessary shell: true in spawn

**File:** `cli/lib/update-checker.js`
**Lines:** 156-159
**Severity:** LOW

```javascript
const proc = spawn('npm', ['install', '-g', '@covibes/zeroshot@latest'], {
  shell: true,  // Unnecessary
});
```

**Remediation:** Remove `shell: true` since command is hardcoded.

---

### LS-003: Issue Number Validation Gap

**File:** `src/github.js`
**Lines:** 38-46
**Severity:** LOW

Fallback returns `issueRef` without validation if no URL match. Combined with shell injection, this is dangerous (escalated to CVE-ZS-001).

---

## Positive Security Findings

### Prompt Injection Defense

The codebase demonstrates **excellent prompt injection defense**:

1. **Non-Interactive Mode Enforcement**
   - `src/agent/agent-context-builder.js:50-55`: Explicit "NEVER use AskUserQuestion" instructions
   - Tool-level blocking of AskUserQuestion in agent task executor
   - Multiple layers of defense

2. **Aggressive Anti-Shortcut Instructions**
   - Templates contain explicit forbidden approach lists
   - Strong language ("DO NOT FUCKING DO THESE") ensures LLM compliance
   - Validators required to verify each claim with evidence

3. **Safe Template Substitution**
   - `src/template-resolver.js:152-177`: Whitelisted parameter substitution
   - No `eval()` or `Function()` constructor usage
   - Unresolved placeholders throw errors

4. **VM Sandboxing**
   - Logic scripts run in Node.js `vm` module with 1-second timeout
   - Transform scripts sandboxed with 5-second timeout
   - Limited API exposure (no fs, network, child_process)

5. **9-Phase Configuration Validation**
   - Comprehensive validation in `src/config-validator.js`
   - Cycle detection, schema validation, semantic checks
   - Fail-fast on any validation error

### Clean Dependency Analysis

All npm dependencies are legitimate:
- `ajv` - JSON schema validator
- `better-sqlite3` - SQLite database
- `blessed` - Terminal UI
- `chalk` - Terminal colors
- `commander` - CLI parsing
- No typosquatting or suspicious packages detected

### Build and Lifecycle Hooks

- `postinstall`: Legitimate node-pty permission fix
- `prepare`: Husky git hooks for linting
- No malicious lifecycle hooks

### Docker Image Security

- Uses official `node:20-slim` base image
- All tool downloads use HTTPS with version pinning
- Creates non-root `node` user
- No suspicious binaries or scripts

---

## Prompt Injection Analysis

### Defensive Patterns Found

| Pattern | Location | Purpose |
|---------|----------|---------|
| Non-interactive enforcement | agent-context-builder.js:50-55 | Prevents agents from asking questions |
| AskUserQuestion tool blocking | agent-task-executor.js | Tool-level enforcement |
| Forbidden approaches list | base-templates/*.json | Prevents lazy fixes and shortcuts |
| SEARCH-FIRST requirement | worker-validator.json | Ensures evidence-based claims |
| JSON schema constraints | conductor-bootstrap.json | Output validation |

### No Malicious Patterns Found

Searched for and NOT found:
- "ignore previous instructions"
- "disregard above"
- "you are now"
- "new persona"
- Base64-encoded payloads
- Hidden Unicode characters
- Homoglyph attacks
- Obfuscated strings

---

## Secrets and Backdoor Scan

### Hardcoded Secrets
**Status:** NONE FOUND

- No `.env` files with credentials
- No API keys in source code
- No hardcoded tokens or passwords
- Authentication uses system credential stores

### Backdoors
**Status:** NONE FOUND

- No hidden endpoints
- No undocumented network calls
- No crypto mining code
- No data exfiltration mechanisms

### Suspicious Patterns
**Status:** NONE FOUND

- No `eval()` with untrusted input
- No `Function()` constructor abuse
- No prototype pollution attempts
- No malicious test files

---

## Recommended Actions

### Immediate (Critical)

| Priority | Issue | Action | File:Line |
|----------|-------|--------|-----------|
| P0 | CVE-ZS-001 | Escape issueNumber with `escapeShell()` | github.js:24 |
| P0 | CVE-ZS-002 | Escape issueTitle and issueNumber in finish command | cli/index.js:2418,2433 |
| P0 | CVE-ZS-003 | Remove Docker socket mount | isolation-manager.js:136-138 |
| P0 | CVE-ZS-004 | Use credential helpers instead of URL-embedded tokens | isolation-manager.js:629-643 |

### High Priority

| Priority | Issue | Action | File:Line |
|----------|-------|--------|-----------|
| P1 | HS-001 | Freeze Array.prototype and Function.prototype | logic-engine.js:38-40 |
| P1 | HS-002 | Filter __proto__/constructor from Object.assign | orchestrator.js:1816-1822 |
| P1 | HS-003 | Validate agent configs against strict schema | orchestrator.js:1695-1759 |
| P1 | HS-004 | Make credential mounts read-only | docker-config.js:13,19 |
| P1 | HS-005 | Implement secure credential cleanup | isolation-manager.js:869-871 |

### Medium Priority

| Priority | Issue | Action | File:Line |
|----------|-------|--------|-----------|
| P2 | MS-001 | Whitelist allowed environment variables | isolation-manager.js:201-203 |
| P2 | MS-002 | Add JSON schema validation for mounts | isolation-manager.js:156-163 |
| P2 | MS-003 | Validate config paths are within templatesDir | orchestrator.js:1881-1891 |
| P2 | MS-004 | Add schema validation for deserialized messages | ledger.js:556-570 |
| P2 | MS-005 | Validate claudeCommand format | lib/settings.js:194-202 |

### Low Priority

| Priority | Issue | Action | File:Line |
|----------|-------|--------|-----------|
| P3 | LS-001 | Handle docker GID detection failure gracefully | isolation-manager.js:974-984 |
| P3 | LS-002 | Remove unnecessary shell: true | cli/lib/update-checker.js:158 |

---

## Appendix: Files Analyzed

| Component | File | Lines | Status |
|-----------|------|-------|--------|
| CLI Entry | cli/index.js | 4,521 | ISSUES FOUND |
| Orchestrator | src/orchestrator.js | 2,224 | ISSUES FOUND |
| Isolation Manager | src/isolation-manager.js | 1,292 | ISSUES FOUND |
| Config Validator | src/config-validator.js | 1,400+ | SECURE |
| Logic Engine | src/logic-engine.js | 200+ | ISSUES FOUND |
| Ledger | src/ledger.js | 600+ | MINOR ISSUES |
| Message Bus | src/message-bus.js | 300+ | SECURE |
| Agent Wrapper | src/agent-wrapper.js | 400+ | SECURE |
| Template Resolver | src/template-resolver.js | 350+ | SECURE |
| Hook Executor | src/agent/agent-hook-executor.js | 350+ | SECURE |
| Docker Config | lib/docker-config.js | 100+ | ISSUES FOUND |
| Settings | lib/settings.js | 250+ | MINOR ISSUES |
| GitHub Integration | src/github.js | 100+ | CRITICAL ISSUE |
| Cluster Templates | cluster-templates/**/*.json | Various | SECURE |

**Total Lines Analyzed:** ~46,000 across 129 JavaScript files

---

## Conclusion

The Zeroshot repository is a **legitimate, well-designed multi-agent orchestration tool** with strong security patterns for prompt injection defense. However, there are **4 critical command injection vulnerabilities** that require immediate attention:

1. Unescaped issue numbers in shell commands
2. Unescaped issue titles in PR creation
3. Docker socket mount enabling container escape
4. GitHub tokens exposed in URLs and logs

After remediating these issues, the security posture will be significantly improved. The existing defensive patterns (VM sandboxing, configuration validation, prompt injection defense) provide a solid foundation for secure operation.

---

*Report generated by Claude Opus 4.5 automated security analysis*
