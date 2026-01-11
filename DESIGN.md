# Zeroshot: Multi-Agent Orchestration Engine

## Design Document

**Version:** 5.2.1
**Last Updated:** January 2026

---

## Table of Contents

1. [Overview and Philosophy](#1-overview-and-philosophy)
2. [Architecture](#2-architecture)
3. [Core Components](#3-core-components)
4. [Message Passing System](#4-message-passing-system)
5. [Agent Lifecycle](#5-agent-lifecycle)
6. [Orchestration and Cluster Management](#6-orchestration-and-cluster-management)
7. [Isolation Modes](#7-isolation-modes)
8. [Configuration and Templates](#8-configuration-and-templates)
9. [Conductor and Task Classification](#9-conductor-and-task-classification)
10. [Validation Flow](#10-validation-flow)
11. [CLI Structure](#11-cli-structure)
12. [Key Design Patterns](#12-key-design-patterns)
13. [Critical Implementation Details](#13-critical-implementation-details)

---

## 1. Overview and Philosophy

### What is Zeroshot?

Zeroshot is an autonomous multi-agent coordination engine that orchestrates teams of AI agents to complete software engineering tasks. Instead of a single agent accumulating context drift and taking shortcuts, Zeroshot deploys specialized agent teams that validate each other's work.

### Core Principles

| Principle | Description |
|-----------|-------------|
| **Decoupled Agents** | Agents don't call each other directly; they publish messages to a shared bus |
| **Immutable Event Log** | All state transitions recorded in SQLite ledger for audit, debugging, and resume |
| **Stateless Execution** | Agents can crash and resume from the ledger without losing state |
| **Cost-Optimized Routing** | Conductor classifies tasks to route to minimal viable team |
| **Verification > Implementation** | Validators don't write code, so they can't lie about correctness |

### Design Goals

- **Fail fast** on configuration errors (not runtime)
- **Survive interruptions** via crash recovery and resume
- **Multi-tenant safe** with file locking and process isolation
- **Extensible** through templates, hooks, and custom logic scripts

---

## 2. Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                           CLI Layer                              │
│  (run, list, status, logs, resume, stop, kill, watch, export)   │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Orchestrator                             │
│  - Cluster lifecycle management                                  │
│  - Agent spawning and state tracking                            │
│  - Dynamic operations handling                                   │
│  - Isolation mode setup                                          │
└─────────────────────────────────────────────────────────────────┘
                                 │
            ┌────────────────────┼────────────────────┐
            ▼                    ▼                    ▼
    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
    │   Agent 1    │    │   Agent 2    │    │   Agent N    │
    │  (Conductor) │    │   (Worker)   │    │ (Validator)  │
    └──────────────┘    └──────────────┘    └──────────────┘
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                         Message Bus                              │
│  - Pub/sub event routing                                        │
│  - Topic-based subscriptions                                    │
│  - WebSocket broadcasting                                       │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                           Ledger                                 │
│  - SQLite persistence (WAL mode)                                │
│  - Immutable event log                                          │
│  - Cross-process visibility                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Input (Issue/Text)
        │
        ▼
┌───────────────┐
│   Conductor   │ ──── Classifies task (Complexity × TaskType)
└───────────────┘
        │
        ▼ CLUSTER_OPERATIONS
┌───────────────┐
│  Orchestrator │ ──── Spawns appropriate agent team
└───────────────┘
        │
        ▼ ISSUE_OPENED
┌───────────────┐
│    Worker     │ ──── Implements the task
└───────────────┘
        │
        ▼ IMPLEMENTATION_READY
┌───────────────┐
│   Validator   │ ──── Reviews and approves/rejects
└───────────────┘
        │
        ▼ VALIDATION_RESULT (approved=true)
┌───────────────┐
│   Complete    │ ──── Cluster stops, PR created (if --pr/--ship)
└───────────────┘
```

---

## 3. Core Components

### 3.1 Orchestrator (`src/orchestrator.js`)

The central coordinator for cluster lifecycle and agent management.

**Responsibilities:**
- Cluster creation, persistence, and file locking
- Agent spawning and state tracking
- Zombie detection (PID mismatch detection)
- Dynamic operations handling (CLUSTER_OPERATIONS)
- Isolation mode setup (Docker/Worktree)
- Resume logic for failure recovery

**Key Data Structure:**
```javascript
clusters: Map<clusterId, {
  id: string,
  config: ClusterConfig,
  state: 'running' | 'stopped' | 'failed',
  messageBus: MessageBus,
  ledger: Ledger,
  agents: Agent[],
  createdAt: number,
  pid: number,
  failureInfo?: { agentId, error, timestamp },
  isolation?: { enabled, containerId, image, workDir, manager },
  worktree?: { enabled, path, branch, repoRoot }
}>
```

**Key Methods:**
| Method | Description |
|--------|-------------|
| `start(config, input)` | Initialize cluster with agents |
| `stop(clusterId)` | Graceful shutdown (preserves workspace) |
| `kill(clusterId)` | Force shutdown (full cleanup) |
| `resume(clusterId, prompt)` | Restart from last workflow trigger |
| `getStatus(clusterId)` | Status with zombie detection |

### 3.2 Ledger (`src/ledger.js`)

Immutable event log with SQLite persistence.

**Schema:**
```sql
CREATE TABLE messages (
  id TEXT PRIMARY KEY,
  timestamp INTEGER,
  topic TEXT,
  sender TEXT,
  receiver TEXT,
  content_text TEXT,
  content_data TEXT,
  metadata TEXT,
  cluster_id TEXT
);

CREATE INDEX idx_cluster_topic ON messages(cluster_id, topic);
CREATE INDEX idx_cluster_timestamp ON messages(cluster_id, timestamp);
```

**Features:**
- WAL mode for concurrent reads
- Write-after-close guards
- Cache invalidation on append
- Cross-process polling for UI/watchers

### 3.3 MessageBus (`src/message-bus.js`)

High-level pub/sub API over Ledger.

**Key Methods:**
```javascript
publish(message)              // Ledger append + topic emission
subscribe(callback)           // All-message listener
subscribeTopic(topic, cb)     // Topic-specific listener
batchPublish(messages)        // Atomic multi-message publish
addWebSocketClient(ws)        // Real-time UI broadcasting
```

### 3.4 LogicEngine (`src/logic-engine.js`)

Sandboxed JavaScript execution for trigger conditions.

**Features:**
- Node.js VM isolation
- 1-second timeout enforcement
- No fs/network access
- Frozen prototypes (security hardening)

**Available API in Logic Scripts:**
```javascript
ledger.query({ topic, sender, since, limit })
ledger.findLast({ topic })
ledger.count({ topic })
cluster.getAgents()
cluster.getAgentsByRole(role)
helpers.allResponded(agents, topic, since)
helpers.hasConsensus(topic, since)
```

---

## 4. Message Passing System

### Topic Taxonomy

| Topic | Direction | Purpose |
|-------|-----------|---------|
| `ISSUE_OPENED` | system → agents | Bootstrap message with task |
| `PLAN_READY` | planner → workers | Planning complete |
| `IMPLEMENTATION_READY` | worker → validator | Code ready for review |
| `VALIDATION_RESULT` | validator → worker | Approval or rejection |
| `CLUSTER_COMPLETE` | agent → orchestrator | Success terminal |
| `CLUSTER_FAILED` | agent → orchestrator | Failure terminal |
| `CLUSTER_OPERATIONS` | conductor → orchestrator | Dynamic agent spawn |
| `AGENT_OUTPUT` | agent → ledger | Streaming task output |
| `AGENT_ERROR` | agent → orchestrator | Recoverable failure |
| `TOKEN_USAGE` | agent → ledger | Cost tracking |

### Message Structure

```javascript
{
  cluster_id: string,      // Required: scope to cluster
  topic: string,           // Required: message type
  sender: string,          // Required: agent ID or 'system'
  receiver: string,        // Default: broadcast
  content: {
    text: string,          // Human-readable message
    data: {                // Structured data (JSON)
      // topic-specific fields
    }
  },
  metadata: {              // Optional routing hints
    _republished: boolean, // For conductor re-publishing
    source: string
  },
  timestamp: number,       // Auto-generated
  id: string              // Auto-generated UUID
}
```

### Pub/Sub Patterns

1. **Event-driven triggers**: Agents subscribe to topics, wake on match
2. **Logic scripts**: Trigger conditions with JS predicates
3. **Atomic batch publishing**: Task completion messages published together
4. **Workflow-triggering topics**: Subset used for resume logic

---

## 5. Agent Lifecycle

### State Machine

```
┌──────┐    trigger     ┌────────────────┐
│ idle │ ─────────────► │evaluating_logic│
└──────┘                └────────────────┘
    ▲                           │
    │                     logic = true
    │                           ▼
    │                   ┌────────────────┐
    │                   │building_context│
    │                   └────────────────┘
    │                           │
    │                           ▼
    │                   ┌────────────────┐
    └───────────────────│ executing_task │
        task complete   └────────────────┘
```

### Trigger Evaluation

1. Message arrives on bus
2. Check if agent's triggers match topic
3. If trigger has logic script:
   - Create sandbox context
   - Evaluate in LogicEngine (1s timeout)
4. If logic returns true, execute action

### Context Building

**Sources** (from `contextStrategy`):
- `ISSUE_OPENED`: The task definition
- `AGENT_OUTPUT`: Previous iterations
- `VALIDATION_RESULT`: Feedback on rejections

**Example Configuration:**
```javascript
contextStrategy: {
  sources: [
    { topic: "ISSUE_OPENED", limit: 1 },
    { topic: "VALIDATION_RESULT", since: "last_task_end", limit: 3 }
  ],
  format: "chronological",
  maxTokens: 100000
}
```

**Overflow Protection:**
- MAX_CONTEXT_CHARS = 500k (~125k tokens)
- Truncates oldest context first
- Prevents "Prompt is too long" crashes

### Task Execution

1. Spawn subprocess: `claude --print --output-format stream-json`
2. Stream `result.content` chunks
3. Publish `AGENT_OUTPUT` messages per chunk
4. Parse stream-json for tool invocation tracking
5. On completion, batch-publish: `TOKEN_USAGE` + `TASK_COMPLETED` + hooks

### Hook System

**Hook Types:**
| Hook | When | Use Case |
|------|------|----------|
| `onStart` | Before task | Publish setup messages |
| `onComplete` | After task | Publish results, git operations |
| `onError` | On failure | Retry logic, error messages |

**Actions:**
- `publish_message`: Emit to message bus
- `execute_command`: Run shell command
- `git_commit` / `git_push`: Version control (worktree mode)

**Transform Scripts:**
```javascript
hooks: {
  onComplete: {
    action: "publish_message",
    transform: {
      engine: "javascript",
      script: "return { topic: 'CLUSTER_COMPLETE', content: { text: 'Done' } }"
    }
  }
}
```

---

## 6. Orchestration and Cluster Management

### Cluster Lifecycle

```
NEW ──► START ──► RUNNING ──► STOP ──► STOPPED
                     │
                     ├──► KILL ──► KILLED
                     │
                     └──► FAILED
```

### Persistence

**Location:** `~/.zeroshot/clusters.json` (file-locked)

```json
{
  "cluster-abc123": {
    "id": "cluster-abc123",
    "config": { ... },
    "state": "running",
    "createdAt": 1704067200000,
    "pid": 12345,
    "agents": [
      { "id": "worker", "state": "idle", "iteration": 1 }
    ]
  }
}
```

### CLUSTER_OPERATIONS

Dynamic agent spawning via conductor messages:

```javascript
{
  topic: 'CLUSTER_OPERATIONS',
  content: {
    data: {
      complexity: 'STANDARD',
      taskType: 'TASK',
      operations: [
        { action: 'load_config', config: { base: 'worker-validator', params: {...} } },
        { action: 'publish', topic: 'ISSUE_OPENED', content: {...} }
      ]
    }
  }
}
```

**Operation Types:**
| Action | Description |
|--------|-------------|
| `add_agents` | Spawn new agents |
| `remove_agents` | Stop and remove agents |
| `update_agent` | Modify agent config at runtime |
| `publish` | Publish message to bus |
| `load_config` | Resolve template and add agents |

### Resume Capability

**Resume Types:**
1. **Failure resume**: Restart with error context
2. **Clean resume**: Restart from last workflow trigger

**Process:**
1. Detect last workflow-triggering message
2. Find agents matching trigger conditions
3. Re-evaluate trigger logic
4. Resume matching agents with context

---

## 7. Isolation Modes

### 7.1 Worktree Isolation (`--worktree`)

Lightweight git-based isolation without Docker.

**Mechanism:**
1. Create new branch from HEAD
2. Create worktree at `/tmp/zeroshot-worktrees/{clusterId}`
3. All agent operations run in worktree

**Cleanup:**
- `stop()`: Preserve worktree + branch for resume
- `kill()`: Remove worktree, preserve branch

**Advantages:**
- Instant setup (<1s)
- No Docker dependency
- Perfect for PR workflows

### 7.2 Docker Isolation (`--docker`)

Full environment isolation with container.

**Flow:**
1. Check Docker availability
2. Auto-build image if missing
3. Create container with workspace mount
4. Mount credentials (gh, git, SSH)
5. Run agent tasks inside container

**Mount Presets:**
```javascript
dockerMounts: ['gh', 'git', 'ssh', 'aws', 'terraform', 'kube', 'gcloud']
```

**Custom Mounts:**
```javascript
dockerMounts: [
  { host: '~/.ssh', container: '/root/.ssh', readonly: true }
]
```

**Environment Passthrough:**
```javascript
dockerEnvPassthrough: [
  'GITHUB_TOKEN',      // Pass if set
  'TF_VAR_*',         // Pattern matching
  'NODE_ENV=test'     // Force value
]
```

### 7.3 Flag Cascade

```
--ship  ⊃  --pr  ⊃  --worktree
```

| Flag | Isolation | PR | Auto-merge |
|------|-----------|----|-----------|
| (none) | None | No | No |
| `--worktree` | Worktree | No | No |
| `--pr` | Worktree | Yes | No |
| `--ship` | Worktree | Yes | Yes |
| `--docker` | Docker | No | No |

---

## 8. Configuration and Templates

### Template Directory Structure

```
cluster-templates/
├── conductor-bootstrap.json       # Main entry point
├── base-templates/
│   ├── single-worker.json         # 1 agent (trivial)
│   ├── worker-validator.json      # 2 agents (simple)
│   ├── full-workflow.json         # 5+ agents (standard)
│   └── debug-workflow.json        # Debug variant
```

### Template Parameterization

**Template Definition:**
```json
{
  "params": {
    "worker_model": { "enum": ["haiku", "sonnet", "opus"], "default": "haiku" },
    "max_tokens": { "type": "number", "default": 50000 }
  },
  "agents": [{
    "id": "worker",
    "model": "{{worker_model}}",
    "prompt": "..."
  }]
}
```

**Resolution:**
1. Load base template
2. Deep clone
3. Replace `{{param}}` placeholders
4. Filter conditional agents
5. Verify no unresolved placeholders

### Agent Configuration Schema

```javascript
{
  id: string,                    // Unique within cluster
  role: string,                  // implementation|validator|conductor
  model: string,                 // haiku|sonnet|opus
  timeout: number,               // 0 = no timeout
  maxIterations: number,         // Max retries
  cwd: string,                   // Working directory
  prompt: string | { system, user },
  outputFormat: 'text' | 'json',
  jsonSchema: object,            // For outputFormat: json
  contextStrategy: {
    sources: [{ topic, since, limit }],
    format: 'chronological',
    maxTokens: number
  },
  triggers: [{
    topic: string,
    action: 'execute_task' | 'stop_cluster',
    logic: { engine: 'javascript', script: string }
  }],
  hooks: {
    onStart: HookConfig,
    onComplete: HookConfig,
    onError: HookConfig
  }
}
```

### Configuration Validation

**9-Phase Validation** (`src/config-validator.js`):

| Phase | Check |
|-------|-------|
| 1 | Basic structure (agents array, types) |
| 2 | Message flow (valid DAG, no deadlocks) |
| 3 | Agent-specific (required fields, valid roles) |
| 4 | Logic scripts (syntax, no unsafe ops) |
| 5 | Template variables (proper usage) |
| 6 | Hook semantics (valid actions) |
| 7 | Rule coverage (completion paths) |
| 8 | Cycle detection (circular dependencies) |
| 9 | Configuration semantics (business logic) |

---

## 9. Conductor and Task Classification

### 2D Classification Matrix

```
                    INQUIRY    TASK       DEBUG
           ┌─────────────────────────────────────┐
  TRIVIAL  │  single      single      single    │
  SIMPLE   │  worker-val  worker-val  debug     │
  STANDARD │  full        full        full      │
  CRITICAL │  full(5val)  full(5val)  full(5val)│
           └─────────────────────────────────────┘
```

### Two-Tier Architecture

**Junior Conductor** (Haiku - fast, cheap):
- Handles clear classifications (TRIVIAL → STANDARD)
- Outputs `UNCERTAIN` for ambiguous tasks

**Senior Conductor** (Sonnet - thorough):
- Handles escalations from junior
- Re-analyzes failed operations
- Always outputs definitive classification

### Conductor Output

```javascript
{
  complexity: "TRIVIAL" | "SIMPLE" | "STANDARD" | "CRITICAL",
  taskType: "INQUIRY" | "TASK" | "DEBUG",
  reasoning: "Why this classification (1-2 sentences)"
}
```

### Routing Logic

The conductor's `onComplete` hook transforms the output:

```javascript
const config = helpers.getConfig(complexity, taskType);
return {
  topic: 'CLUSTER_OPERATIONS',
  content: {
    data: {
      operations: [
        { action: 'load_config', config },
        { action: 'publish', topic: 'ISSUE_OPENED', ... }
      ]
    }
  }
};
```

---

## 10. Validation Flow

### Adversarial Testing Philosophy

- Worker implements feature
- Validator (different agent) reviews
- Cannot lie because validator didn't write the code

### Verification Protocol

```
1. SEARCH FIRST (use Glob to find relevant files)
2. READ THE CODE (use Read to inspect implementation)
3. GREP FOR PATTERNS (verify claims exist in codebase)
4. ONLY IF NOT FOUND → add to errors array
```

### Rejection Loop

```
Worker ──► IMPLEMENTATION_READY ──► Validator
                                        │
                                        ▼
                               approved = false?
                                        │
                              ┌─────────┴─────────┐
                              │                   │
                              ▼                   ▼
                        max iterations?      VALIDATION_RESULT
                              │                   │
                              ▼                   │
                        CLUSTER_FAILED            │
                                                  │
                              ◄───────────────────┘
                              │
                              ▼
                         Worker (retry)
```

### Completion Detection

```javascript
subscribeToClusterTopic('VALIDATION_RESULT', (message) => {
  if (message.content?.data?.approved === true) {
    messageBus.publish({ topic: 'CLUSTER_COMPLETE', ... });
  }
});
```

---

## 11. CLI Structure

### Main Commands

```bash
# Cluster Operations
zeroshot run <issue|text>         # Start cluster
zeroshot list                     # List all clusters
zeroshot status <id>              # Cluster details
zeroshot logs <id> [-f]           # Stream logs
zeroshot resume <id> [prompt]     # Resume stopped/failed
zeroshot stop <id>                # Graceful stop
zeroshot kill <id>                # Force kill
zeroshot kill-all                 # Kill all running

# UI and Export
zeroshot watch                    # TUI dashboard
zeroshot export <id>              # Export conversation
zeroshot attach <id>              # Attach to daemon

# Configuration
zeroshot settings                 # View/modify settings
zeroshot agents list              # Available agents
```

### Isolation Flags

```bash
zeroshot run 123                  # Local, no isolation
zeroshot run 123 --worktree       # Git worktree isolation
zeroshot run 123 --docker         # Docker container isolation
zeroshot run 123 --pr             # Worktree + auto PR
zeroshot run 123 --ship           # Worktree + PR + auto-merge
zeroshot run 123 -d               # Daemon mode (background)
```

### UX Modes

| Mode | Behavior on Ctrl+C |
|------|-------------------|
| Foreground (`run`) | Stops cluster |
| Daemon (`-d`) | Detaches only |
| Attach (`attach`) | Detaches only |

---

## 12. Key Design Patterns

### 1. Pub/Sub with Event Sourcing
All state changes are messages published to immutable ledger. No direct agent-to-agent calls.

### 2. Agent Wrapper Pattern
AgentWrapper decorates raw config with lifecycle management, trigger evaluation, context building.

### 3. Logic Engine Sandbox
JavaScript predicates evaluated in isolated VM with timeout, preventing deadlocks.

### 4. File Locking for Multi-Process Safety
`clusters.json` protected with proper-lockfile for concurrent reads, serialized writes.

### 5. Atomic Batch Publishing
Task completion messages published in single transaction to prevent interleaving.

### 6. Mock Injection for Testing
TaskRunner DI pattern allows mocking Claude execution without real API calls.

### 7. Context Overflow Defense
Ledger-based context with maxTokens enforcement + fallback truncation.

### 8. Isolation as First-Class Abstraction
IsolationManager abstracts Docker vs Worktree, allowing swap without changing agent code.

### 9. Resume from Ledger State
Orchestrator reconstructs cluster state purely from ledger + saved config.

---

## 13. Critical Implementation Details

### Subscription Race Condition (Issue #31)

**Problem:** EventEmitter doesn't replay past events. If agent completes before subscriptions registered, `CLUSTER_COMPLETE` is lost.

**Solution:** Register ALL subscriptions BEFORE starting agents and publishing `ISSUE_OPENED`.

### Worktree CWD Injection Bug

**Problem:** Dynamic template agents ran in main directory instead of worktree.

**Solution:** Inject `cluster.worktree.path` into every agent config in `_opAddAgents()`.

### Write-After-Close Race

**Problem:** Ledger appends after close cause SQLITE_CANTOPEN errors.

**Solution:** Set `_closed = true` BEFORE closing DB, guard all writes.

### Message Interleaving

**Problem:** Other agents' messages appear between `TOKEN_USAGE` and `TASK_COMPLETED`.

**Solution:** Use `ledger.batchAppend()` for atomicity (SQLite transaction).

### Zombie Cluster Detection

**Problem:** Cluster marked 'running' but process died.

**Solution:** Track PID, use `process.kill(pid, 0)` to check existence.

---

## Appendix: File Structure

```
zeroshot/
├── cli/
│   ├── index.js              # CLI entry point (Commander.js)
│   └── lib/
│       └── update-checker.js # Auto-update logic
├── src/
│   ├── orchestrator.js       # Cluster lifecycle
│   ├── ledger.js             # SQLite persistence
│   ├── message-bus.js        # Pub/sub layer
│   ├── logic-engine.js       # JS sandbox
│   ├── config-validator.js   # 9-phase validation
│   ├── template-resolver.js  # Template parameterization
│   ├── isolation-manager.js  # Docker/Worktree isolation
│   ├── github.js             # GitHub issue fetching
│   └── agent/
│       ├── agent-wrapper.js
│       ├── agent-context-builder.js
│       ├── agent-task-executor.js
│       ├── agent-hook-executor.js
│       └── agent-trigger-evaluator.js
├── cluster-templates/
│   ├── conductor-bootstrap.json
│   └── base-templates/
│       ├── single-worker.json
│       ├── worker-validator.json
│       ├── full-workflow.json
│       └── debug-workflow.json
├── lib/
│   ├── settings.js           # User settings management
│   └── docker-config.js      # Docker mount presets
└── tests/
    ├── unit/
    └── integration/
```

---

*This document describes the architecture of Zeroshot v5.2.1*
