# Life Management Agentic System (LMAS)
## Complete Technical Design Document

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Overview](#2-system-overview)
3. [Core Architecture](#3-core-architecture)
4. [Key Components](#4-key-components)
5. [Data Models & Contracts](#5-data-models--contracts)
6. [Inter-Agent Communication](#6-inter-agent-communication)
7. [Task Management System](#7-task-management-system)
8. [Scheduling System](#8-scheduling-system)
9. [State Management](#9-state-management)
10. [Security & Access Control](#10-security--access-control)
11. [Tool System](#11-tool-system)
12. [User Interaction Layer](#12-user-interaction-layer)
13. [Observability & Monitoring](#13-observability--monitoring)
14. [Extension & Plugin Architecture](#14-extension--plugin-architecture)
15. [Implementation Roadmap](#15-implementation-roadmap)

---

## 1. Executive Summary

LMAS is a modular, event-driven multi-agent system designed to manage life's bureaucracy autonomously. The system operates as a "virtual executive team" where specialized agents handle different life domains (finance, medical, household, etc.) while coordinating through a central orchestration layer.

### Design Principles

1. **Agent Autonomy**: Agents operate proactively without constant user input
2. **Loose Coupling**: Agents communicate through well-defined contracts, not direct dependencies
3. **Observability First**: Every action, state change, and decision is logged and trackable
4. **Security by Design**: Sensitive data access is audited, encrypted, and permission-controlled
5. **Extensibility**: New agents, tools, and capabilities can be added without system changes
6. **Resilience**: System continues operating even when individual agents fail

---

## 2. System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           LMAS - High Level Architecture                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  CFO Agent  │  │Medical Agent│  │Household Agt│  │  ... Agent  │        │
│  │  (Finance)  │  │  (Health)   │  │  (Home)     │  │  (Custom)   │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │
│         │                │                │                │               │
│         └────────────────┴────────────────┴────────────────┘               │
│                                   │                                         │
│                    ┌──────────────▼──────────────┐                         │
│                    │      MESSAGE BUS / EVENT    │                         │
│                    │         BACKBONE            │                         │
│                    └──────────────┬──────────────┘                         │
│                                   │                                         │
│    ┌──────────────────────────────┼──────────────────────────────┐         │
│    │                              │                              │         │
│    ▼                              ▼                              ▼         │
│ ┌──────────────┐    ┌──────────────────────┐    ┌──────────────────┐       │
│ │  Orchestrator │    │   State Manager      │    │  Task Scheduler  │       │
│ │  (Coordinator)│    │   (Persistence)      │    │  (Cron/Events)   │       │
│ └──────────────┘    └──────────────────────┘    └──────────────────┘       │
│                                                                             │
│ ┌───────────────────────────────────────────────────────────────────┐      │
│ │                        INFRASTRUCTURE LAYER                        │      │
│ ├───────────┬───────────┬───────────┬───────────┬───────────────────┤      │
│ │Tool Engine│ Security  │ Audit Log │  Storage  │ Notification Svc  │      │
│ └───────────┴───────────┴───────────┴───────────┴───────────────────┘      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Core Architecture

### 3.1 Architectural Style

The system follows an **Event-Driven Architecture (EDA)** combined with **Actor Model** principles:

- Each agent is an independent actor with its own state and behavior
- Agents communicate exclusively through messages (no shared mutable state)
- Events drive workflow progression and inter-agent coordination
- A central event bus enables pub/sub patterns for loose coupling

### 3.2 Core Subsystems

| Subsystem | Responsibility |
|-----------|----------------|
| **Agent Runtime** | Executes agent logic, manages lifecycle |
| **Message Bus** | Routes messages between agents and services |
| **Task Engine** | Manages task creation, dependencies, execution |
| **Scheduler** | Triggers time-based and event-based actions |
| **State Store** | Persists agent state, task state, activity logs |
| **Tool Registry** | Manages available tools and their execution |
| **Security Gateway** | Handles authentication, authorization, encryption |
| **Notification Service** | Manages user alerts and input requests |
| **Orchestrator** | Coordinates multi-agent workflows and meetings |

---

## 4. Key Components

### 4.1 Agent

An Agent is the fundamental unit of work. Each agent has:

```
┌─────────────────────────────────────────────────────────────────┐
│                          AGENT                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │   Persona   │    │   Context   │    │    Tools    │         │
│  │ (Identity)  │    │  (Memory)   │    │ (Abilities) │         │
│  └─────────────┘    └─────────────┘    └─────────────┘         │
│                                                                 │
│  ┌─────────────────────────────────────────────────────┐       │
│  │                 EXECUTION ENGINE                     │       │
│  │  ┌─────────┐  ┌──────────┐  ┌────────────────┐      │       │
│  │  │ Planner │──│ Executor │──│ Result Handler │      │       │
│  │  └─────────┘  └──────────┘  └────────────────┘      │       │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
│  ┌──────────────────────┐    ┌──────────────────────┐          │
│  │     Task Queue       │    │     State Machine    │          │
│  │  (Pending/Active)    │    │  (Lifecycle Status)  │          │
│  └──────────────────────┘    └──────────────────────┘          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Agent Lifecycle States

```
                    ┌──────────────┐
                    │  INITIALIZING │
                    └───────┬──────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │                                       │
        ▼                                       │
┌──────────────┐                        ┌──────┴───────┐
│    IDLE      │◄───────────────────────│   EXECUTING  │
│ (Waiting for │                        │   (Running   │
│   schedule)  │────────────────────────►   tasks)     │
└──────┬───────┘                        └──────┬───────┘
       │                                       │
       │         ┌──────────────┐              │
       │         │  WAITING_IO  │◄─────────────┘
       │         │ (User input/ │
       │         │  ext. data)  │
       │         └──────┬───────┘
       │                │
       ▼                ▼
┌──────────────────────────┐
│        SUSPENDED         │
│  (Paused by user/error)  │
└──────────────────────────┘
```

---

## 5. Data Models & Contracts

### 5.1 Core Entities

#### Persona Definition

```typescript
interface Persona {
  id: string;                          // Unique identifier
  name: string;                        // Display name (e.g., "CFO")
  role: string;                        // Role description
  domain: string;                      // Primary domain (finance, medical, etc.)
  
  instructions: {
    systemPrompt: string;              // Core behavioral instructions
    goals: string[];                   // High-level objectives
    constraints: string[];             // Operational boundaries
    communication_style: string;       // How to interact with user/agents
  };
  
  capabilities: {
    tools: string[];                   // Tool IDs this agent can use
    permissions: Permission[];         // Data/action permissions
    delegationRules: DelegationRule[]; // What can be delegated to whom
  };
  
  scheduling: {
    defaultSchedule: CronExpression[]; // When to run automatically
    triggers: EventTrigger[];          // Events that activate agent
  };
  
  relationships: {
    reports_to?: string;               // Parent agent ID
    supervises: string[];              // Child agent IDs
    collaborates_with: string[];       // Peer agent IDs
  };
  
  metadata: {
    version: string;
    created_at: timestamp;
    updated_at: timestamp;
    created_by: string;
  };
}
```

#### Agent Instance

```typescript
interface AgentInstance {
  id: string;                          // Instance ID
  persona_id: string;                  // Reference to persona definition
  user_id: string;                     // Owner user
  
  state: {
    status: AgentStatus;               // Current lifecycle state
    current_task_id?: string;          // Active task being executed
    last_active: timestamp;
    error?: ErrorInfo;
  };
  
  context: {
    short_term: ContextEntry[];        // Recent conversation/actions
    working_memory: Record<string, any>; // Current session data
    long_term_ref: string;             // Reference to persistent memory store
  };
  
  task_queue: {
    pending: TaskReference[];
    active: TaskReference[];
    blocked: TaskReference[];
  };
  
  metrics: {
    tasks_completed: number;
    tasks_failed: number;
    average_task_duration_ms: number;
    last_error_at?: timestamp;
  };
}
```

#### Task

```typescript
interface Task {
  id: string;
  agent_id: string;                    // Assigned agent
  
  definition: {
    type: TaskType;                    // scheduled | triggered | delegated | user_requested
    title: string;
    description: string;
    instructions: string;              // Detailed execution instructions
    
    input: {
      required: InputSpec[];           // Required inputs with types
      optional: InputSpec[];
      provided: Record<string, any>;   // Already available inputs
    };
    
    output: {
      expected: OutputSpec[];          // Expected outputs
      produced: Record<string, any>;   // Actual outputs (filled after execution)
    };
  };
  
  dependencies: {
    depends_on: TaskDependency[];      // Tasks that must complete first
    blocks: string[];                  // Tasks waiting on this one
    required_resources: ResourceLock[];
  };
  
  execution: {
    status: TaskStatus;
    priority: Priority;
    created_at: timestamp;
    scheduled_for?: timestamp;
    started_at?: timestamp;
    completed_at?: timestamp;
    
    attempts: ExecutionAttempt[];      // History of execution attempts
    current_step?: string;             // Current step in multi-step task
    progress_percent?: number;
    
    timeout_ms?: number;
    retry_policy?: RetryPolicy;
  };
  
  audit: {
    created_by: string;                // User or agent ID
    delegation_chain: string[];        // If delegated, track origin
    modifications: AuditEntry[];
  };
}

type TaskStatus = 
  | 'pending'           // Waiting in queue
  | 'blocked'           // Waiting on dependencies
  | 'ready'             // Dependencies met, can execute
  | 'running'           // Currently executing
  | 'waiting_input'     // Needs user/external input
  | 'waiting_agent'     // Waiting on another agent
  | 'completed'         // Successfully finished
  | 'failed'            // Execution failed
  | 'cancelled'         // Manually cancelled
  | 'expired';          // Timed out
```

#### Message

```typescript
interface Message {
  id: string;
  timestamp: timestamp;
  
  routing: {
    from: string;                      // Sender ID (agent, user, system)
    to: string | string[];             // Recipient(s)
    reply_to?: string;                 // Original message ID if reply
    correlation_id?: string;           // Groups related messages
  };
  
  content: {
    type: MessageType;
    payload: any;                      // Type-specific content
    attachments?: Attachment[];
  };
  
  metadata: {
    priority: Priority;
    ttl_ms?: number;                   // Time to live
    requires_ack: boolean;
    encrypted: boolean;
  };
}

type MessageType =
  | 'task_request'          // Request to perform a task
  | 'task_delegation'       // Delegating task to another agent
  | 'task_update'           // Progress update
  | 'task_complete'         // Task completion notification
  | 'information_share'     // Sharing data/context
  | 'information_request'   // Requesting data from another agent
  | 'meeting_invite'        // Request for multi-agent coordination
  | 'meeting_contribution'  // Input during agent meeting
  | 'user_notification'     // Alert for user
  | 'user_input_request'    // Request user input
  | 'user_input_response'   // User's response
  | 'system_event'          // System-level event
  | 'heartbeat';            // Agent health check
```

### 5.2 Enumerations

```typescript
type AgentStatus = 
  | 'initializing'
  | 'idle'
  | 'executing'
  | 'waiting_io'
  | 'suspended'
  | 'error'
  | 'terminated';

type Priority = 'critical' | 'high' | 'normal' | 'low' | 'background';

type Permission = {
  resource: string;         // Resource identifier
  actions: ('read' | 'write' | 'delete' | 'execute')[];
  conditions?: Condition[]; // Optional access conditions
};

interface DelegationRule {
  task_types: string[];     // What task types can be delegated
  to_agents: string[];      // Who can receive delegation
  requires_approval: boolean;
  max_delegation_depth: number;
}
```

---

## 6. Inter-Agent Communication

### 6.1 Message Bus Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           MESSAGE BUS                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │                    TOPIC EXCHANGES                           │       │
│  ├──────────────┬──────────────┬──────────────┬────────────────┤       │
│  │ agent.{id}.* │ task.*       │ meeting.*    │ system.*       │       │
│  │              │              │              │                │       │
│  │ • commands   │ • created    │ • scheduled  │ • health       │       │
│  │ • events     │ • updated    │ • started    │ • config       │       │
│  │ • queries    │ • completed  │ • concluded  │ • errors       │       │
│  └──────────────┴──────────────┴──────────────┴────────────────┘       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │                    ROUTING LAYER                             │       │
│  │  • Pattern matching (wildcards, filters)                     │       │
│  │  • Priority queuing                                          │       │
│  │  • Dead letter handling                                      │       │
│  │  • Message persistence (for reliability)                     │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │                    DELIVERY GUARANTEES                       │       │
│  │  • At-least-once delivery                                    │       │
│  │  • Ordered delivery per-agent                                │       │
│  │  • Acknowledgment tracking                                   │       │
│  │  • Retry with exponential backoff                            │       │
│  └─────────────────────────────────────────────────────────────┘       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Communication Patterns

#### Direct Messaging
Point-to-point communication between two agents.

```typescript
// Agent A sends to Agent B
messageBus.send({
  to: 'agent-b-id',
  content: {
    type: 'information_request',
    payload: {
      query: 'What is the current monthly budget allocation?',
      context: { ... }
    }
  }
});
```

#### Broadcast
One-to-many communication for announcements.

```typescript
// CFO broadcasts budget update to all relevant agents
messageBus.publish('domain.finance.budget_updated', {
  payload: {
    month: '2024-03',
    changes: { ... }
  }
});
```

#### Request-Response
Synchronous-style communication with correlation.

```typescript
// Request with expected response
const response = await messageBus.request({
  to: 'medical-agent-id',
  content: {
    type: 'information_request',
    payload: { query: 'List upcoming appointments' }
  },
  timeout_ms: 30000
});
```

### 6.3 Agent Meetings (Multi-Agent Coordination)

For complex decisions requiring multiple agents:

```typescript
interface Meeting {
  id: string;
  
  setup: {
    organizer: string;            // Agent who called meeting
    participants: string[];       // Required attendees
    optional_participants: string[];
    
    agenda: AgendaItem[];
    scheduled_at: timestamp;
    max_duration_ms: number;
  };
  
  context: {
    topic: string;
    background: string;
    shared_documents: string[];   // References to shared context
    decisions_needed: string[];
  };
  
  execution: {
    status: 'scheduled' | 'in_progress' | 'concluded' | 'cancelled';
    started_at?: timestamp;
    concluded_at?: timestamp;
    
    contributions: MeetingContribution[];
    decisions: Decision[];
    action_items: TaskReference[];
  };
  
  minutes: {
    summary: string;
    key_points: string[];
    dissenting_views: string[];
    follow_up_meeting?: string;   // If needed
  };
}

interface AgendaItem {
  id: string;
  title: string;
  description: string;
  presenter: string;              // Agent responsible for this item
  time_allocation_ms: number;
  required_inputs: string[];
  expected_output: 'decision' | 'information' | 'action_items';
}

interface MeetingContribution {
  agent_id: string;
  agenda_item_id: string;
  timestamp: timestamp;
  content: {
    type: 'information' | 'opinion' | 'proposal' | 'concern' | 'vote';
    message: string;
    supporting_data?: any;
  };
}

interface Decision {
  id: string;
  agenda_item_id: string;
  description: string;
  decided_by: 'consensus' | 'majority' | 'organizer' | 'escalated';
  outcome: string;
  rationale: string;
  dissenters?: string[];
}
```

### 6.4 Meeting Protocol

```
┌────────────────────────────────────────────────────────────────────────┐
│                    MEETING EXECUTION FLOW                               │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  1. SCHEDULING                                                         │
│     Organizer → Message Bus → [meeting.scheduled] → Participants       │
│                                                                        │
│  2. PREPARATION (async, before meeting)                                │
│     Each participant prepares their contributions                      │
│     └─► Gathers relevant data                                         │
│     └─► Formulates positions                                          │
│     └─► Identifies concerns/questions                                 │
│                                                                        │
│  3. EXECUTION (orchestrated by Meeting Coordinator)                    │
│     ┌─────────────────────────────────────────────────────────┐       │
│     │ For each agenda item:                                    │       │
│     │   a. Presenter shares information                        │       │
│     │   b. Other agents contribute (round-robin or priority)   │       │
│     │   c. Discussion/clarification                            │       │
│     │   d. Decision/conclusion                                 │       │
│     │   e. Record action items                                 │       │
│     └─────────────────────────────────────────────────────────┘       │
│                                                                        │
│  4. CONCLUSION                                                         │
│     • Generate meeting minutes                                         │
│     • Distribute decisions to all participants                         │
│     • Create tasks for action items                                    │
│     • Update shared context                                            │
│                                                                        │
│  5. FOLLOW-UP                                                          │
│     • Action items become tasks in agent queues                        │
│     • Schedule follow-up meeting if needed                             │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Task Management System

### 7.1 Task Lifecycle

```
                                    ┌─────────────┐
                                    │   CREATED   │
                                    └──────┬──────┘
                                           │
                           ┌───────────────┼───────────────┐
                           │               │               │
                           ▼               ▼               ▼
                    ┌──────────┐    ┌──────────┐    ┌──────────┐
                    │ SCHEDULED│    │  BLOCKED │    │  READY   │
                    │(future)  │    │(deps)    │    │(can run) │
                    └────┬─────┘    └────┬─────┘    └────┬─────┘
                         │               │               │
                         │               │ deps met      │
                         │               ▼               │
                         └──────────►READY◄──────────────┘
                                       │
                                       ▼
                              ┌────────────────┐
                              │    RUNNING     │
                              └───────┬────────┘
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
              ▼                       ▼                       ▼
      ┌──────────────┐       ┌──────────────┐        ┌──────────────┐
      │WAITING_INPUT │       │WAITING_AGENT │        │  COMPLETED   │
      │(user/ext)    │       │(sub-task)    │        │              │
      └──────┬───────┘       └──────┬───────┘        └──────────────┘
             │                      │
             │ input received       │ sub-task done
             │                      │
             └─────────►RUNNING◄────┘
                          │
                          │ failure
                          ▼
                   ┌──────────────┐     retry?     ┌──────────────┐
                   │    FAILED    │────────────────│   RUNNING    │
                   └──────────────┘                └──────────────┘
```

### 7.2 Dependency Resolution

```typescript
interface TaskDependency {
  task_id: string;                    // Dependent task
  type: DependencyType;
  condition?: DependencyCondition;
}

type DependencyType =
  | 'completion'      // Must complete successfully
  | 'data'            // Needs specific output data
  | 'resource'        // Needs resource to be available
  | 'approval'        // Needs approval decision
  | 'time';           // Must wait until specific time

interface DependencyCondition {
  field?: string;                     // Specific output field required
  operator?: 'exists' | 'equals' | 'greater_than' | 'contains';
  value?: any;
}

// Dependency Resolution Algorithm
class DependencyResolver {
  
  async resolveTaskDependencies(task: Task): Promise<ResolutionResult> {
    const dependencies = task.dependencies.depends_on;
    const results: DependencyCheck[] = [];
    
    for (const dep of dependencies) {
      const check = await this.checkDependency(dep);
      results.push(check);
    }
    
    const allMet = results.every(r => r.satisfied);
    const blockers = results.filter(r => !r.satisfied);
    
    return {
      ready: allMet,
      blockers,
      estimated_unblock_time: this.estimateUnblockTime(blockers)
    };
  }
  
  private async checkDependency(dep: TaskDependency): Promise<DependencyCheck> {
    const dependentTask = await this.taskStore.get(dep.task_id);
    
    switch (dep.type) {
      case 'completion':
        return {
          dependency: dep,
          satisfied: dependentTask.execution.status === 'completed'
        };
        
      case 'data':
        const hasData = dep.condition?.field
          ? dependentTask.definition.output.produced[dep.condition.field] !== undefined
          : Object.keys(dependentTask.definition.output.produced).length > 0;
        return { dependency: dep, satisfied: hasData };
        
      // ... other cases
    }
  }
}
```

### 7.3 Task Execution Engine

```typescript
class TaskExecutor {
  
  async execute(task: Task, agent: AgentInstance): Promise<ExecutionResult> {
    const execution = new TaskExecution(task, agent);
    
    try {
      // 1. Validate preconditions
      await execution.validatePreconditions();
      
      // 2. Acquire required resources
      await execution.acquireResources();
      
      // 3. Load context
      const context = await this.buildExecutionContext(task, agent);
      
      // 4. Execute with LLM
      const result = await this.executeWithLLM(task, agent, context);
      
      // 5. Process results
      await execution.processResults(result);
      
      // 6. Release resources
      await execution.releaseResources();
      
      return execution.getResult();
      
    } catch (error) {
      return execution.handleError(error);
    }
  }
  
  private async executeWithLLM(
    task: Task, 
    agent: AgentInstance,
    context: ExecutionContext
  ): Promise<LLMResult> {
    
    const persona = await this.personaStore.get(agent.persona_id);
    
    const prompt = this.buildPrompt({
      systemInstructions: persona.instructions.systemPrompt,
      taskInstructions: task.definition.instructions,
      availableTools: this.getToolsForAgent(agent),
      currentContext: context,
      constraints: persona.instructions.constraints
    });
    
    // Execute with tool loop
    return await this.llmClient.complete({
      prompt,
      tools: this.getToolDefinitions(agent),
      maxIterations: 10,
      onToolCall: async (toolCall) => {
        // Log tool usage
        await this.auditLog.record({
          type: 'tool_execution',
          agent_id: agent.id,
          task_id: task.id,
          tool: toolCall.name,
          input: toolCall.input
        });
        
        // Execute tool
        return await this.toolEngine.execute(toolCall, agent);
      }
    });
  }
}
```

### 7.4 Parallel Task Execution

Agents can work on multiple independent tasks concurrently:

```typescript
class AgentTaskManager {
  private activeExecutions: Map<string, TaskExecution> = new Map();
  private maxConcurrent: number = 3;
  
  async processTaskQueue(agent: AgentInstance): Promise<void> {
    while (true) {
      // Get tasks that are ready to execute
      const readyTasks = await this.getReadyTasks(agent);
      
      // Filter out tasks with dependencies on currently executing tasks
      const independentTasks = this.filterIndependent(readyTasks, this.activeExecutions);
      
      // Start new executions up to limit
      const availableSlots = this.maxConcurrent - this.activeExecutions.size;
      const tasksToStart = independentTasks.slice(0, availableSlots);
      
      for (const task of tasksToStart) {
        this.startExecution(task, agent);
      }
      
      // Wait for any execution to complete or new task to arrive
      await this.waitForChange();
    }
  }
  
  private async startExecution(task: Task, agent: AgentInstance): Promise<void> {
    const execution = this.executor.execute(task, agent);
    this.activeExecutions.set(task.id, execution);
    
    execution.then(result => {
      this.activeExecutions.delete(task.id);
      this.handleCompletion(task, result);
    }).catch(error => {
      this.activeExecutions.delete(task.id);
      this.handleError(task, error);
    });
  }
}
```

---

## 8. Scheduling System

### 8.1 Schedule Types

```typescript
interface Schedule {
  id: string;
  agent_id: string;
  
  trigger: ScheduleTrigger;
  
  action: {
    type: 'create_task' | 'run_check' | 'send_report' | 'trigger_meeting';
    config: any;
  };
  
  constraints: {
    enabled: boolean;
    valid_from?: timestamp;
    valid_until?: timestamp;
    max_executions?: number;
    blackout_periods?: TimeRange[];
  };
  
  execution_history: ScheduleExecution[];
}

type ScheduleTrigger =
  | { type: 'cron'; expression: string }                    // Cron expression
  | { type: 'interval'; every_ms: number }                  // Fixed interval
  | { type: 'event'; event_pattern: string }                // Event-triggered
  | { type: 'condition'; check: ConditionCheck }            // Condition-based
  | { type: 'dependent'; after_schedule: string; delay_ms?: number };

interface ConditionCheck {
  query: string;              // How to check condition
  expected: any;              // Expected value
  check_interval_ms: number;  // How often to check
}
```

### 8.2 Scheduler Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           SCHEDULER                                       │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    TRIGGER PROCESSORS                           │     │
│  ├────────────────┬────────────────┬────────────────┬─────────────┤     │
│  │  Cron Engine   │ Event Listener │Condition Poller│ Dependency  │     │
│  │                │                │                │  Tracker    │     │
│  │ • Parse exprs  │ • Subscribe to │ • Periodic     │ • Track     │     │
│  │ • Calculate    │   event bus    │   condition    │   schedule  │     │
│  │   next run     │ • Pattern      │   evaluation   │   chains    │     │
│  │ • Fire timers  │   matching     │ • Trigger on   │             │     │
│  │                │                │   match        │             │     │
│  └────────────────┴────────────────┴────────────────┴─────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    EXECUTION QUEUE                              │     │
│  │  • Priority ordering                                            │     │
│  │  • Deduplication (prevent double-firing)                        │     │
│  │  • Rate limiting                                                │     │
│  │  • Blackout period enforcement                                  │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    ACTION DISPATCHER                            │     │
│  │  • Create tasks in agent queues                                 │     │
│  │  • Send messages to message bus                                 │     │
│  │  • Record execution in history                                  │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 8.3 Common Schedule Patterns

```typescript
// Daily morning briefing
{
  trigger: { type: 'cron', expression: '0 8 * * *' },
  action: {
    type: 'create_task',
    config: {
      title: 'Daily Financial Summary',
      instructions: 'Prepare summary of yesterday\'s transactions and today\'s scheduled payments'
    }
  }
}

// Weekly team meeting
{
  trigger: { type: 'cron', expression: '0 9 * * MON' },
  action: {
    type: 'trigger_meeting',
    config: {
      participants: ['cfo-agent', 'tax-agent', 'investment-agent'],
      agenda: ['Weekly budget review', 'Upcoming payments', 'Investment opportunities']
    }
  }
}

// Event-triggered: New transaction detected
{
  trigger: { type: 'event', event_pattern: 'finance.transaction.created' },
  action: {
    type: 'create_task',
    config: {
      title: 'Categorize Transaction',
      instructions: 'Categorize the new transaction and check against budget'
    }
  }
}

// Condition-based: Low balance alert
{
  trigger: {
    type: 'condition',
    check: {
      query: 'SELECT balance FROM accounts WHERE id = "checking"',
      expected: { operator: 'less_than', value: 1000 },
      check_interval_ms: 3600000  // Check hourly
    }
  },
  action: {
    type: 'create_task',
    config: {
      title: 'Low Balance Alert',
      priority: 'high',
      instructions: 'Alert user about low balance and suggest fund transfer'
    }
  }
}
```

---

## 9. State Management

### 9.1 State Categories

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        STATE MANAGEMENT LAYERS                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    EPHEMERAL STATE (In-Memory)                   │   │
│  │  • Current execution context                                     │   │
│  │  • Active tool sessions                                          │   │
│  │  • Real-time metrics                                             │   │
│  │  Lifetime: Current session only                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    SESSION STATE (Redis/Cache)                   │   │
│  │  • Working memory                                                │   │
│  │  • Recent conversation history                                   │   │
│  │  • Task execution state                                          │   │
│  │  • Pending user inputs                                           │   │
│  │  Lifetime: Hours to days, auto-expire                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    PERSISTENT STATE (Database)                   │   │
│  │  • Agent configurations                                          │   │
│  │  • Task history                                                  │   │
│  │  • Long-term memory/knowledge                                    │   │
│  │  • Audit logs                                                    │   │
│  │  • User data references                                          │   │
│  │  Lifetime: Permanent                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    EXTERNAL STATE (Integrations)                 │   │
│  │  • Bank account data                                             │   │
│  │  • Calendar events                                               │   │
│  │  • Medical records                                               │   │
│  │  • Third-party service state                                     │   │
│  │  Lifetime: Managed externally, cached locally                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 9.2 State Store Interface

```typescript
interface StateStore {
  // Agent state
  getAgentState(agentId: string): Promise<AgentInstance>;
  updateAgentState(agentId: string, update: Partial<AgentInstance>): Promise<void>;
  
  // Task state
  getTask(taskId: string): Promise<Task>;
  updateTask(taskId: string, update: Partial<Task>): Promise<void>;
  queryTasks(filter: TaskFilter): Promise<Task[]>;
  
  // Context/Memory
  getContext(agentId: string, type: 'short_term' | 'working' | 'long_term'): Promise<any>;
  appendContext(agentId: string, entry: ContextEntry): Promise<void>;
  pruneContext(agentId: string, retention: RetentionPolicy): Promise<void>;
  
  // Activity log
  logActivity(entry: ActivityLogEntry): Promise<void>;
  queryActivityLog(filter: ActivityFilter): Promise<ActivityLogEntry[]>;
}

interface ContextEntry {
  timestamp: timestamp;
  type: 'message' | 'task_result' | 'observation' | 'decision' | 'user_input';
  content: any;
  relevance_score?: number;  // For retrieval prioritization
  expires_at?: timestamp;
}

interface ActivityLogEntry {
  id: string;
  timestamp: timestamp;
  agent_id: string;
  task_id?: string;
  
  activity: {
    type: ActivityType;
    description: string;
    details: any;
  };
  
  state_snapshot?: {
    agent_status: AgentStatus;
    active_tasks: number;
    queue_depth: number;
  };
}

type ActivityType =
  | 'status_change'
  | 'task_started'
  | 'task_completed'
  | 'task_failed'
  | 'tool_execution'
  | 'message_sent'
  | 'message_received'
  | 'user_interaction'
  | 'decision_made'
  | 'error_occurred'
  | 'resource_accessed';
```

### 9.3 State Snapshots for Observability

```typescript
interface AgentSnapshot {
  timestamp: timestamp;
  agent_id: string;
  
  status: {
    current: AgentStatus;
    since: timestamp;
    reason?: string;
  };
  
  execution: {
    current_task?: {
      id: string;
      title: string;
      started_at: timestamp;
      current_step: string;
      progress_percent: number;
    };
    
    waiting_for?: {
      type: 'user_input' | 'external_data' | 'other_agent' | 'resource';
      details: string;
      waiting_since: timestamp;
    };
  };
  
  queue: {
    pending_count: number;
    blocked_count: number;
    next_scheduled?: {
      task_id: string;
      scheduled_for: timestamp;
    };
  };
  
  recent_activity: ActivityLogEntry[];  // Last N entries
  
  health: {
    error_rate_1h: number;
    avg_task_duration_1h_ms: number;
    last_successful_task?: timestamp;
    last_error?: {
      timestamp: timestamp;
      message: string;
    };
  };
}
```

---

## 10. Security & Access Control

### 10.1 Security Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        SECURITY ARCHITECTURE                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    AUTHENTICATION LAYER                         │     │
│  │  • User authentication (OAuth, API keys)                        │     │
│  │  • Agent identity verification                                  │     │
│  │  • Service-to-service authentication                            │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    AUTHORIZATION LAYER                          │     │
│  │  • Role-based access control (RBAC)                             │     │
│  │  • Attribute-based access control (ABAC)                        │     │
│  │  • Permission evaluation engine                                 │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    DATA PROTECTION                              │     │
│  │  • Encryption at rest (AES-256)                                 │     │
│  │  • Encryption in transit (TLS 1.3)                              │     │
│  │  • Field-level encryption for sensitive data                    │     │
│  │  • Data masking for logs                                        │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                              │                                           │
│                              ▼                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    AUDIT & COMPLIANCE                           │     │
│  │  • Complete audit trail                                         │     │
│  │  • Access logging                                               │     │
│  │  • Anomaly detection                                            │     │
│  │  • Compliance reporting                                         │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Permission Model

```typescript
interface PermissionPolicy {
  id: string;
  name: string;
  
  subjects: {
    agents?: string[];           // Specific agent IDs
    agent_roles?: string[];      // Agent roles (CFO, Medical, etc.)
    all_agents?: boolean;
  };
  
  resources: {
    type: ResourceType;
    identifiers?: string[];      // Specific resources
    patterns?: string[];         // Wildcard patterns
  };
  
  actions: Action[];
  
  conditions?: {
    time_window?: TimeRange;
    require_user_approval?: boolean;
    max_frequency?: RateLimit;
    only_for_tasks?: string[];   // Only during specific task types
  };
  
  effect: 'allow' | 'deny';
  priority: number;              // Higher = evaluated first
}

type ResourceType =
  | 'financial_account'
  | 'financial_transaction'
  | 'medical_record'
  | 'personal_document'
  | 'calendar'
  | 'contact'
  | 'household_device'
  | 'external_service'
  | 'agent_data'
  | 'user_preference';

type Action =
  | 'read'
  | 'write'
  | 'delete'
  | 'execute'
  | 'share'
  | 'delegate';

// Example policies
const examplePolicies: PermissionPolicy[] = [
  {
    id: 'cfo-read-all-finance',
    name: 'CFO can read all financial data',
    subjects: { agent_roles: ['cfo'] },
    resources: { type: 'financial_account' },
    actions: ['read'],
    effect: 'allow',
    priority: 100
  },
  {
    id: 'cfo-write-finance-with-approval',
    name: 'CFO writes require approval over threshold',
    subjects: { agent_roles: ['cfo'] },
    resources: { type: 'financial_transaction' },
    actions: ['write'],
    conditions: {
      require_user_approval: true  // For amounts > threshold
    },
    effect: 'allow',
    priority: 100
  },
  {
    id: 'medical-only-medical',
    name: 'Medical agent restricted to medical data',
    subjects: { agent_roles: ['medical'] },
    resources: { type: 'financial_account' },
    actions: ['read', 'write', 'delete'],
    effect: 'deny',
    priority: 200
  }
];
```

### 10.3 Sensitive Data Handling

```typescript
interface SensitiveDataConfig {
  data_classifications: DataClassification[];
  handling_rules: HandlingRule[];
  retention_policies: RetentionPolicy[];
}

interface DataClassification {
  id: string;
  name: string;                  // e.g., 'PII', 'Financial', 'Medical'
  sensitivity_level: 1 | 2 | 3 | 4 | 5;  // 5 = most sensitive
  
  identifiers: {
    field_patterns?: string[];   // Regex patterns for field names
    content_patterns?: string[]; // Regex patterns for content
    data_types?: string[];       // Explicit data types
  };
  
  handling: {
    encrypt_at_rest: boolean;
    encrypt_in_transit: boolean;
    mask_in_logs: boolean;
    require_audit: boolean;
    allowed_retention_days?: number;
  };
}

interface HandlingRule {
  classification_id: string;
  
  storage: {
    allowed_stores: string[];
    encryption_key_id: string;
  };
  
  access: {
    require_mfa?: boolean;
    require_justification?: boolean;
    max_access_duration_ms?: number;
  };
  
  transmission: {
    allowed_channels: string[];
    require_encryption: boolean;
  };
  
  logging: {
    log_access: boolean;
    log_content: boolean;
    mask_fields?: string[];
  };
}

// Data access with security
class SecureDataAccessor {
  async access(
    requester: AgentInstance,
    resource: ResourceReference,
    action: Action,
    justification?: string
  ): Promise<AccessResult> {
    
    // 1. Check permissions
    const permitted = await this.permissionEngine.evaluate(
      requester, resource, action
    );
    
    if (!permitted.allowed) {
      await this.auditLog.logDeniedAccess(requester, resource, action, permitted.reason);
      throw new AccessDeniedError(permitted.reason);
    }
    
    // 2. Check if approval required
    if (permitted.requiresApproval) {
      const approval = await this.requestUserApproval(requester, resource, action, justification);
      if (!approval.granted) {
        throw new ApprovalDeniedError();
      }
    }
    
    // 3. Fetch data with decryption
    const data = await this.dataStore.get(resource, {
      decrypt: true,
      accessor: requester.id
    });
    
    // 4. Audit log
    await this.auditLog.logAccess({
      accessor: requester.id,
      resource: resource.id,
      action,
      timestamp: Date.now(),
      justification,
      data_classification: data.classification
    });
    
    return { data, accessId: generateAccessId() };
  }
}
```

---

## 11. Tool System

### 11.1 Tool Definition

```typescript
interface Tool {
  id: string;
  name: string;
  description: string;           // For LLM understanding
  version: string;
  
  category: ToolCategory;
  
  interface: {
    parameters: ParameterSchema;
    returns: ReturnSchema;
    errors: ErrorSchema[];
  };
  
  execution: {
    type: 'local' | 'api' | 'plugin';
    handler: string;             // Function/endpoint reference
    timeout_ms: number;
    retry_policy?: RetryPolicy;
  };
  
  requirements: {
    permissions: Permission[];
    resources?: string[];        // Required resources
    dependencies?: string[];     // Other tools required
  };
  
  metadata: {
    author: string;
    documentation_url?: string;
    examples: ToolExample[];
  };
}

type ToolCategory =
  | 'data_retrieval'      // Fetch data from sources
  | 'data_modification'   // Create/update/delete data
  | 'communication'       // Send messages, notifications
  | 'analysis'            // Compute, analyze, transform
  | 'external_service'    // Interact with third-party APIs
  | 'file_operation'      // Read/write files
  | 'scheduling'          // Manage schedules
  | 'agent_control';      // Control other agents

interface ParameterSchema {
  type: 'object';
  properties: Record<string, ParameterDefinition>;
  required: string[];
}

interface ParameterDefinition {
  type: 'string' | 'number' | 'boolean' | 'array' | 'object';
  description: string;
  enum?: any[];
  default?: any;
  validation?: ValidationRule[];
}

interface ToolExample {
  description: string;
  input: Record<string, any>;
  expected_output: any;
}
```

### 11.2 Tool Registry

```typescript
class ToolRegistry {
  private tools: Map<string, Tool> = new Map();
  private handlers: Map<string, ToolHandler> = new Map();
  
  register(tool: Tool, handler: ToolHandler): void {
    this.validateTool(tool);
    this.tools.set(tool.id, tool);
    this.handlers.set(tool.id, handler);
  }
  
  getToolsForAgent(agent: AgentInstance): Tool[] {
    const persona = this.personaStore.get(agent.persona_id);
    return persona.capabilities.tools
      .map(toolId => this.tools.get(toolId))
      .filter(tool => tool !== undefined);
  }
  
  getToolDefinitionsForLLM(agent: AgentInstance): LLMToolDefinition[] {
    return this.getToolsForAgent(agent).map(tool => ({
      name: tool.id,
      description: tool.description,
      parameters: tool.interface.parameters
    }));
  }
  
  async execute(
    toolId: string,
    params: Record<string, any>,
    context: ExecutionContext
  ): Promise<ToolResult> {
    
    const tool = this.tools.get(toolId);
    if (!tool) throw new ToolNotFoundError(toolId);
    
    // Validate permissions
    await this.validatePermissions(tool, context.agent);
    
    // Validate parameters
    this.validateParameters(tool, params);
    
    // Execute with timeout
    const handler = this.handlers.get(toolId);
    const result = await withTimeout(
      handler.execute(params, context),
      tool.execution.timeout_ms
    );
    
    // Audit log
    await this.auditLog.logToolExecution({
      tool_id: toolId,
      agent_id: context.agent.id,
      task_id: context.task?.id,
      params: this.maskSensitiveParams(params, tool),
      result_summary: this.summarizeResult(result),
      duration_ms: result.duration_ms
    });
    
    return result;
  }
}
```

### 11.3 Example Tool Definitions

```typescript
// Financial Tools
const financialTools: Tool[] = [
  {
    id: 'finance.get_account_balance',
    name: 'Get Account Balance',
    description: 'Retrieve the current balance of a financial account',
    category: 'data_retrieval',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          account_id: {
            type: 'string',
            description: 'The unique identifier of the account'
          },
          include_pending: {
            type: 'boolean',
            description: 'Whether to include pending transactions',
            default: false
          }
        },
        required: ['account_id']
      },
      returns: {
        type: 'object',
        properties: {
          balance: { type: 'number' },
          currency: { type: 'string' },
          pending_amount: { type: 'number' },
          as_of: { type: 'string', format: 'datetime' }
        }
      }
    },
    requirements: {
      permissions: [{ resource: 'financial_account', actions: ['read'] }]
    }
  },
  
  {
    id: 'finance.create_transfer',
    name: 'Create Transfer',
    description: 'Initiate a transfer between accounts',
    category: 'data_modification',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          from_account: { type: 'string' },
          to_account: { type: 'string' },
          amount: { type: 'number' },
          currency: { type: 'string' },
          memo: { type: 'string' }
        },
        required: ['from_account', 'to_account', 'amount']
      }
    },
    requirements: {
      permissions: [
        { resource: 'financial_account', actions: ['read'] },
        { resource: 'financial_transaction', actions: ['write'] }
      ]
    }
  }
];

// Communication Tools
const communicationTools: Tool[] = [
  {
    id: 'notify.send_user_notification',
    name: 'Send User Notification',
    description: 'Send a notification to the user',
    category: 'communication',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          title: { type: 'string' },
          message: { type: 'string' },
          priority: { type: 'string', enum: ['low', 'normal', 'high', 'urgent'] },
          action_required: { type: 'boolean' },
          action_options: {
            type: 'array',
            items: { type: 'string' }
          }
        },
        required: ['title', 'message']
      }
    }
  },
  
  {
    id: 'notify.request_user_input',
    name: 'Request User Input',
    description: 'Request information or a decision from the user',
    category: 'communication',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          prompt: { type: 'string' },
          input_type: {
            type: 'string',
            enum: ['text', 'choice', 'file', 'confirmation', 'date', 'amount']
          },
          options: { type: 'array', items: { type: 'string' } },
          timeout_hours: { type: 'number', default: 24 },
          default_value: { type: 'string' }
        },
        required: ['prompt', 'input_type']
      }
    }
  }
];

// Agent Coordination Tools
const coordinationTools: Tool[] = [
  {
    id: 'agent.delegate_task',
    name: 'Delegate Task',
    description: 'Delegate a task to another agent',
    category: 'agent_control',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          target_agent: { type: 'string' },
          task_definition: {
            type: 'object',
            properties: {
              title: { type: 'string' },
              description: { type: 'string' },
              instructions: { type: 'string' },
              priority: { type: 'string' },
              deadline: { type: 'string', format: 'datetime' }
            }
          },
          context_to_share: { type: 'object' },
          await_completion: { type: 'boolean', default: false }
        },
        required: ['target_agent', 'task_definition']
      }
    }
  },
  
  {
    id: 'agent.request_information',
    name: 'Request Information from Agent',
    description: 'Request specific information from another agent',
    category: 'agent_control',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          target_agent: { type: 'string' },
          query: { type: 'string' },
          context: { type: 'object' },
          urgency: { type: 'string', enum: ['low', 'normal', 'high'] }
        },
        required: ['target_agent', 'query']
      }
    }
  },
  
  {
    id: 'agent.schedule_meeting',
    name: 'Schedule Agent Meeting',
    description: 'Schedule a coordination meeting with other agents',
    category: 'agent_control',
    interface: {
      parameters: {
        type: 'object',
        properties: {
          participants: { type: 'array', items: { type: 'string' } },
          topic: { type: 'string' },
          agenda: { type: 'array', items: { type: 'string' } },
          preferred_time: { type: 'string', format: 'datetime' },
          duration_minutes: { type: 'number', default: 30 }
        },
        required: ['participants', 'topic', 'agenda']
      }
    }
  }
];
```

---

## 12. User Interaction Layer

### 12.1 Input Handling

```typescript
interface UserInput {
  id: string;
  user_id: string;
  timestamp: timestamp;
  
  content: {
    type: UserInputType;
    data: any;
  };
  
  context: {
    responding_to?: string;       // Input request ID
    target_agent?: string;        // Specific agent
    target_task?: string;         // Specific task
  };
  
  metadata: {
    source: 'api' | 'cli' | 'webhook';
    client_info?: any;
  };
}

type UserInputType =
  | 'text'              // Free-form text
  | 'choice'            // Selection from options
  | 'file'              // File upload
  | 'image'             // Image upload
  | 'confirmation'      // Yes/No
  | 'structured_data'   // JSON/form data
  | 'command';          // Direct command

interface InputRequest {
  id: string;
  agent_id: string;
  task_id?: string;
  
  request: {
    prompt: string;
    type: UserInputType;
    options?: string[];           // For choice type
    schema?: object;              // For structured_data type
    file_types?: string[];        // For file/image types
    default_value?: any;
  };
  
  timing: {
    created_at: timestamp;
    expires_at?: timestamp;
    reminder_intervals?: number[];
  };
  
  status: 'pending' | 'responded' | 'expired' | 'cancelled';
  response?: UserInput;
}
```

### 12.2 Notification System

```typescript
interface Notification {
  id: string;
  user_id: string;
  
  source: {
    agent_id: string;
    task_id?: string;
  };
  
  content: {
    title: string;
    message: string;
    details?: any;
    
    actions?: NotificationAction[];
  };
  
  delivery: {
    channels: NotificationChannel[];
    priority: NotificationPriority;
    
    sent_at?: timestamp;
    delivered_at?: timestamp;
    read_at?: timestamp;
  };
  
  status: 'pending' | 'sent' | 'delivered' | 'read' | 'actioned' | 'dismissed';
}

type NotificationChannel = 'in_app' | 'email' | 'sms' | 'push' | 'webhook';
type NotificationPriority = 'low' | 'normal' | 'high' | 'urgent';

interface NotificationAction {
  id: string;
  label: string;
  type: 'link' | 'api_call' | 'input_request';
  config: any;
}

class NotificationService {
  async send(notification: Notification): Promise<void> {
    // Determine channels based on priority and user preferences
    const channels = this.resolveChannels(notification);
    
    for (const channel of channels) {
      await this.deliverToChannel(notification, channel);
    }
    
    // Update status
    await this.notificationStore.update(notification.id, {
      status: 'sent',
      'delivery.sent_at': Date.now()
    });
  }
  
  async requestInput(request: InputRequest): Promise<UserInput> {
    // Create notification for input request
    const notification = this.createInputNotification(request);
    await this.send(notification);
    
    // Wait for response (with timeout)
    return this.waitForResponse(request);
  }
}
```

### 12.3 Command Interface (Headless API)

```typescript
// Core API endpoints for headless operation

interface LMASApi {
  // Agent Management
  agents: {
    list(): Promise<AgentInstance[]>;
    get(agentId: string): Promise<AgentInstance>;
    getSnapshot(agentId: string): Promise<AgentSnapshot>;
    suspend(agentId: string): Promise<void>;
    resume(agentId: string): Promise<void>;
    configure(agentId: string, config: Partial<AgentConfig>): Promise<void>;
  };
  
  // Task Management
  tasks: {
    list(filter?: TaskFilter): Promise<Task[]>;
    get(taskId: string): Promise<Task>;
    create(task: TaskCreation): Promise<Task>;
    cancel(taskId: string): Promise<void>;
    retry(taskId: string): Promise<Task>;
    prioritize(taskId: string, priority: Priority): Promise<void>;
  };
  
  // User Input
  input: {
    pending(): Promise<InputRequest[]>;
    respond(requestId: string, response: UserInput): Promise<void>;
    dismiss(requestId: string): Promise<void>;
  };
  
  // Notifications
  notifications: {
    list(filter?: NotificationFilter): Promise<Notification[]>;
    markRead(notificationId: string): Promise<void>;
    action(notificationId: string, actionId: string): Promise<void>;
  };
  
  // Activity & Logs
  activity: {
    stream(filter?: ActivityFilter): AsyncIterator<ActivityLogEntry>;
    query(filter: ActivityFilter): Promise<ActivityLogEntry[]>;
  };
  
  // Personas & Configuration
  personas: {
    list(): Promise<Persona[]>;
    get(personaId: string): Promise<Persona>;
    create(persona: Persona): Promise<Persona>;
    update(personaId: string, update: Partial<Persona>): Promise<Persona>;
    delete(personaId: string): Promise<void>;
  };
  
  // Tools
  tools: {
    list(): Promise<Tool[]>;
    register(tool: Tool): Promise<void>;
    unregister(toolId: string): Promise<void>;
  };
  
  // Meetings
  meetings: {
    list(filter?: MeetingFilter): Promise<Meeting[]>;
    schedule(meeting: MeetingSetup): Promise<Meeting>;
    cancel(meetingId: string): Promise<void>;
    getMinutes(meetingId: string): Promise<MeetingMinutes>;
  };
  
  // System
  system: {
    health(): Promise<SystemHealth>;
    metrics(): Promise<SystemMetrics>;
    config(): Promise<SystemConfig>;
    updateConfig(update: Partial<SystemConfig>): Promise<void>;
  };
}
```

---

## 13. Observability & Monitoring

### 13.1 Observability Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                      OBSERVABILITY STACK                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    METRICS COLLECTION                           │     │
│  │  • Agent status distribution                                    │     │
│  │  • Task throughput/latency                                      │     │
│  │  • Tool execution stats                                         │     │
│  │  • Queue depths                                                 │     │
│  │  • Error rates                                                  │     │
│  │  • Resource utilization                                         │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    LOGGING                                      │     │
│  │  • Structured logs (JSON)                                       │     │
│  │  • Log levels: DEBUG, INFO, WARN, ERROR                         │     │
│  │  • Correlation IDs for request tracing                          │     │
│  │  • Sensitive data masking                                       │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    TRACING                                      │     │
│  │  • Distributed tracing across agents                            │     │
│  │  • Task execution traces                                        │     │
│  │  • Tool call chains                                             │     │
│  │  • Message flow visualization                                   │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                    ALERTING                                     │     │
│  │  • Threshold-based alerts                                       │     │
│  │  • Anomaly detection                                            │     │
│  │  • Alert routing (email, SMS, webhook)                          │     │
│  │  • Escalation policies                                          │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 13.2 Key Metrics

```typescript
interface SystemMetrics {
  timestamp: timestamp;
  
  agents: {
    total: number;
    by_status: Record<AgentStatus, number>;
    active_executions: number;
  };
  
  tasks: {
    created_1h: number;
    completed_1h: number;
    failed_1h: number;
    
    avg_completion_time_ms: number;
    p95_completion_time_ms: number;
    p99_completion_time_ms: number;
    
    queue_depth: number;
    blocked_count: number;
    waiting_input_count: number;
  };
  
  tools: {
    executions_1h: number;
    failures_1h: number;
    by_tool: Record<string, {
      count: number;
      avg_duration_ms: number;
      error_rate: number;
    }>;
  };
  
  messages: {
    sent_1h: number;
    received_1h: number;
    failed_delivery_1h: number;
  };
  
  user_interactions: {
    pending_inputs: number;
    avg_response_time_ms: number;
    notifications_sent_1h: number;
  };
  
  resources: {
    cpu_percent: number;
    memory_percent: number;
    storage_percent: number;
    llm_api_calls_1h: number;
    llm_tokens_used_1h: number;
  };
}

interface AgentMetrics {
  agent_id: string;
  period: TimeRange;
  
  performance: {
    tasks_completed: number;
    tasks_failed: number;
    success_rate: number;
    
    avg_task_duration_ms: number;
    total_active_time_ms: number;
    total_idle_time_ms: number;
    total_waiting_time_ms: number;
  };
  
  interactions: {
    messages_sent: number;
    messages_received: number;
    delegations_made: number;
    delegations_received: number;
    meetings_participated: number;
  };
  
  resource_usage: {
    tool_calls: number;
    llm_calls: number;
    tokens_used: number;
    data_accessed_bytes: number;
  };
  
  errors: {
    count: number;
    by_type: Record<string, number>;
    last_error?: ErrorInfo;
  };
}
```

### 13.3 Real-Time Status Dashboard (Data Model)

```typescript
interface DashboardState {
  last_updated: timestamp;
  
  system_status: 'healthy' | 'degraded' | 'critical';
  
  agents: AgentDashboardItem[];
  
  active_tasks: TaskDashboardItem[];
  
  recent_activity: ActivityLogEntry[];
  
  pending_inputs: InputRequest[];
  
  alerts: Alert[];
}

interface AgentDashboardItem {
  id: string;
  name: string;
  role: string;
  
  status: AgentStatus;
  status_since: timestamp;
  
  current_activity?: {
    task_title: string;
    progress_percent: number;
    started_at: timestamp;
  };
  
  waiting_for?: {
    type: string;
    description: string;
    since: timestamp;
  };
  
  queue_summary: {
    pending: number;
    blocked: number;
    next_scheduled?: timestamp;
  };
  
  health_indicators: {
    error_rate_1h: number;
    avg_response_time_ms: number;
    status: 'good' | 'warning' | 'critical';
  };
}

interface TaskDashboardItem {
  id: string;
  title: string;
  agent_name: string;
  
  status: TaskStatus;
  priority: Priority;
  
  progress?: {
    percent: number;
    current_step: string;
  };
  
  timing: {
    created_at: timestamp;
    started_at?: timestamp;
    estimated_completion?: timestamp;
  };
  
  blockers?: string[];
}
```

---

## 14. Extension & Plugin Architecture

### 14.1 Plugin System

```typescript
interface Plugin {
  manifest: PluginManifest;
  
  // Lifecycle hooks
  onLoad?(context: PluginContext): Promise<void>;
  onUnload?(): Promise<void>;
  
  // Extension points
  personas?: Persona[];
  tools?: Tool[];
  toolHandlers?: Record<string, ToolHandler>;
  schedules?: Schedule[];
  
  // Event handlers
  eventHandlers?: Record<string, EventHandler>;
  
  // Custom services
  services?: Record<string, Service>;
}

interface PluginManifest {
  id: string;
  name: string;
  version: string;
  description: string;
  author: string;
  
  compatibility: {
    lmas_version: string;           // Semver range
  };
  
  permissions: {
    required: Permission[];
    optional: Permission[];
  };
  
  dependencies: {
    plugins?: string[];             // Other required plugins
    tools?: string[];               // Required core tools
  };
  
  configuration: {
    schema: object;                 // JSON Schema for config
    defaults: object;
  };
}

interface PluginContext {
  config: object;                   // Plugin configuration
  logger: Logger;
  
  // Core service access
  messageBus: MessageBus;
  stateStore: StateStore;
  toolRegistry: ToolRegistry;
  scheduler: Scheduler;
  
  // Plugin utilities
  registerTool(tool: Tool, handler: ToolHandler): void;
  registerPersona(persona: Persona): void;
  subscribeToEvent(pattern: string, handler: EventHandler): void;
}
```

### 14.2 Example Plugin: Finance Domain

```typescript
const financePlugin: Plugin = {
  manifest: {
    id: 'lmas-finance',
    name: 'Finance Management',
    version: '1.0.0',
    description: 'Comprehensive financial management capabilities',
    author: 'LMAS Core',
    
    compatibility: { lmas_version: '>=1.0.0' },
    
    permissions: {
      required: [
        { resource: 'financial_account', actions: ['read'] },
        { resource: 'financial_transaction', actions: ['read', 'write'] }
      ],
      optional: [
        { resource: 'external_service', actions: ['execute'] }
      ]
    },
    
    configuration: {
      schema: {
        type: 'object',
        properties: {
          bank_integrations: { type: 'array' },
          budget_alert_threshold: { type: 'number' },
          auto_categorize: { type: 'boolean' }
        }
      },
      defaults: {
        budget_alert_threshold: 0.9,
        auto_categorize: true
      }
    }
  },
  
  personas: [
    {
      id: 'cfo',
      name: 'Chief Financial Officer',
      role: 'Oversees all financial operations',
      domain: 'finance',
      
      instructions: {
        systemPrompt: `You are the CFO of the user's personal finances. Your responsibilities include:
        - Monitoring all accounts and transactions
        - Managing budgets and tracking spending
        - Coordinating with tax and investment specialists
        - Alerting the user to important financial matters
        - Making recommendations for financial health
        
        Always be accurate with numbers. When in doubt, verify before acting.
        For any transaction over $1000, seek user confirmation.`,
        
        goals: [
          'Maintain accurate financial records',
          'Optimize spending within budget',
          'Identify savings opportunities',
          'Ensure bills are paid on time'
        ],
        
        constraints: [
          'Never execute transactions over $1000 without approval',
          'Always verify account balances before transfers',
          'Maintain user privacy - never share financial data externally'
        ],
        
        communication_style: 'Professional and precise. Use numbers and data to support recommendations.'
      },
      
      capabilities: {
        tools: [
          'finance.get_account_balance',
          'finance.list_transactions',
          'finance.create_transfer',
          'finance.categorize_transaction',
          'finance.get_budget_status',
          'notify.send_user_notification',
          'notify.request_user_input',
          'agent.delegate_task',
          'agent.request_information'
        ],
        permissions: [
          { resource: 'financial_account', actions: ['read', 'write'] },
          { resource: 'financial_transaction', actions: ['read', 'write'] }
        ],
        delegationRules: [
          {
            task_types: ['tax_calculation', 'tax_filing'],
            to_agents: ['tax-manager'],
            requires_approval: false,
            max_delegation_depth: 1
          },
          {
            task_types: ['investment_analysis', 'trade_execution'],
            to_agents: ['investment-specialist'],
            requires_approval: true,
            max_delegation_depth: 1
          }
        ]
      },
      
      scheduling: {
        defaultSchedule: [
          '0 8 * * *',   // Daily morning review
          '0 20 * * FRI' // Weekly summary Friday evening
        ],
        triggers: [
          { event: 'finance.transaction.created', condition: 'amount > 500' },
          { event: 'finance.balance.low', condition: 'balance < threshold' }
        ]
      },
      
      relationships: {
        supervises: ['tax-manager', 'investment-specialist', 'budget-tracker'],
        collaborates_with: ['household-manager']
      }
    }
  ],
  
  tools: financialTools,
  
  toolHandlers: {
    'finance.get_account_balance': new AccountBalanceHandler(),
    'finance.list_transactions': new TransactionListHandler(),
    'finance.create_transfer': new TransferHandler(),
    'finance.categorize_transaction': new CategorizationHandler(),
    'finance.get_budget_status': new BudgetStatusHandler()
  },
  
  schedules: [
    {
      id: 'daily-financial-review',
      agent_id: 'cfo',
      trigger: { type: 'cron', expression: '0 8 * * *' },
      action: {
        type: 'create_task',
        config: {
          title: 'Daily Financial Review',
          instructions: 'Review yesterday\'s transactions, check account balances, identify any anomalies'
        }
      }
    },
    {
      id: 'bill-payment-check',
      agent_id: 'cfo',
      trigger: { type: 'cron', expression: '0 9 1,15 * *' },  // 1st and 15th
      action: {
        type: 'create_task',
        config: {
          title: 'Bill Payment Review',
          instructions: 'Check upcoming bills, ensure sufficient funds, schedule payments'
        }
      }
    }
  ],
  
  eventHandlers: {
    'finance.transaction.created': async (event, context) => {
      // Auto-categorize new transactions
      if (context.config.auto_categorize) {
        await context.messageBus.send({
          to: 'cfo',
          content: {
            type: 'task_request',
            payload: {
              title: 'Categorize Transaction',
              instructions: `Categorize transaction: ${event.data.description}`,
              input: { transaction: event.data }
            }
          }
        });
      }
    }
  }
};
```

### 14.3 Persona Template System

```typescript
interface PersonaTemplate {
  id: string;
  name: string;
  description: string;
  
  base_persona: Partial<Persona>;
  
  customization_points: CustomizationPoint[];
  
  required_tools: string[];
  optional_tools: string[];
  
  suggested_schedules: ScheduleTemplate[];
}

interface CustomizationPoint {
  id: string;
  label: string;
  description: string;
  type: 'text' | 'number' | 'boolean' | 'select' | 'multi_select';
  options?: any[];
  default?: any;
  applies_to: string;  // Path in persona (e.g., 'instructions.constraints')
}

// Example: Household Manager Template
const householdManagerTemplate: PersonaTemplate = {
  id: 'template-household-manager',
  name: 'Household Manager',
  description: 'Manages household operations including groceries, maintenance, and supplies',
  
  base_persona: {
    role: 'Manages household operations and maintenance',
    domain: 'household',
    
    instructions: {
      systemPrompt: `You are the household manager responsible for:
        - Tracking grocery needs and creating shopping lists
        - Scheduling and tracking home maintenance
        - Managing household supplies inventory
        - Coordinating with service providers
        
        {{custom_instructions}}`,
      
      goals: [
        'Keep household running smoothly',
        'Prevent maintenance issues through proactive scheduling',
        'Optimize grocery spending',
        '{{custom_goals}}'
      ],
      
      constraints: [
        'Respect budget limits set by CFO',
        '{{custom_constraints}}'
      ]
    }
  },
  
  customization_points: [
    {
      id: 'household_size',
      label: 'Household Size',
      description: 'Number of people in household',
      type: 'number',
      default: 2,
      applies_to: 'context.household_size'
    },
    {
      id: 'dietary_restrictions',
      label: 'Dietary Restrictions',
      description: 'Any dietary restrictions to consider',
      type: 'multi_select',
      options: ['vegetarian', 'vegan', 'gluten-free', 'dairy-free', 'kosher', 'halal'],
      applies_to: 'context.dietary_restrictions'
    },
    {
      id: 'maintenance_frequency',
      label: 'Maintenance Check Frequency',
      description: 'How often to review maintenance needs',
      type: 'select',
      options: ['weekly', 'biweekly', 'monthly'],
      default: 'weekly',
      applies_to: 'scheduling.maintenance_review'
    }
  ],
  
  required_tools: [
    'household.get_inventory',
    'household.update_inventory',
    'household.create_shopping_list',
    'household.schedule_maintenance',
    'notify.send_user_notification'
  ],
  
  optional_tools: [
    'household.order_groceries',
    'household.contact_service_provider',
    'calendar.create_event'
  ],
  
  suggested_schedules: [
    {
      name: 'Weekly Grocery Review',
      trigger: { type: 'cron', expression: '0 10 * * SAT' },
      action: 'Review inventory and prepare shopping list'
    },
    {
      name: 'Monthly Maintenance Check',
      trigger: { type: 'cron', expression: '0 9 1 * *' },
      action: 'Review home maintenance schedule and upcoming needs'
    }
  ]
};

// Factory function to create persona from template
function createPersonaFromTemplate(
  template: PersonaTemplate,
  customizations: Record<string, any>,
  overrides?: Partial<Persona>
): Persona {
  // Deep clone base persona
  const persona = JSON.parse(JSON.stringify(template.base_persona));
  
  // Apply customizations
  for (const point of template.customization_points) {
    const value = customizations[point.id] ?? point.default;
    setNestedValue(persona, point.applies_to, value);
  }
  
  // Replace template variables
  persona.instructions.systemPrompt = persona.instructions.systemPrompt
    .replace('{{custom_instructions}}', customizations.custom_instructions || '');
  
  // Apply overrides
  if (overrides) {
    deepMerge(persona, overrides);
  }
  
  // Add required tools
  persona.capabilities = persona.capabilities || {};
  persona.capabilities.tools = [
    ...template.required_tools,
    ...(customizations.enabled_optional_tools || [])
  ];
  
  return persona as Persona;
}
```

---

## 15. Implementation Roadmap

### Phase 1: Core Infrastructure (Weeks 1-4)

```
Week 1-2: Foundation
├── Project setup and architecture scaffolding
├── Core data models and interfaces
├── Basic state store implementation (SQLite/PostgreSQL)
├── Message bus implementation (in-memory → Redis)
└── Configuration system

Week 3-4: Agent Runtime
├── Agent lifecycle management
├── Basic task execution engine
├── LLM integration layer
├── Tool execution framework
└── Basic scheduling (cron)
```

### Phase 2: Agent Capabilities (Weeks 5-8)

```
Week 5-6: Task System
├── Dependency resolution
├── Parallel task execution
├── Task status tracking
├── Retry and error handling
└── Task queue management

Week 7-8: Inter-Agent Communication
├── Direct messaging
├── Broadcast/pub-sub
├── Request-response pattern
├── Basic meeting coordination
└── Delegation framework
```

### Phase 3: User Interaction (Weeks 9-12)

```
Week 9-10: User Interface Layer
├── API design and implementation
├── Input request handling
├── Notification service
├── Activity streaming
└── Command processing

Week 11-12: Observability
├── Metrics collection
├── Structured logging
├── Distributed tracing
├── Dashboard data models
└── Alerting framework
```

### Phase 4: Security & Extensions (Weeks 13-16)

```
Week 13-14: Security
├── Permission system
├── Data encryption
├── Audit logging
├── Sensitive data handling
└── Access control enforcement

Week 15-16: Plugin System
├── Plugin architecture
├── Plugin lifecycle management
├── Template system
├── First domain plugins (Finance, Household)
└── Documentation
```

### Phase 5: Hardening & Polish (Weeks 17-20)

```
Week 17-18: Testing & Reliability
├── Unit test coverage
├── Integration tests
├── Load testing
├── Failure scenario testing
└── Recovery mechanisms

Week 19-20: Documentation & Examples
├── API documentation
├── Developer guides
├── Example personas
├── Example plugins
└── Deployment guides
```

---

## Appendix A: Technology Recommendations

### Core Stack

| Component | Recommended Technology | Alternatives |
|-----------|----------------------|--------------|
| Language | TypeScript/Node.js | Python, Go |
| Database | PostgreSQL | SQLite (dev), CockroachDB |
| Cache/Session | Redis | Memcached |
| Message Queue | Redis Streams | RabbitMQ, NATS |
| LLM Client | Anthropic SDK | OpenAI, Local LLMs |
| Scheduler | node-cron + custom | Agenda, Bull |
| API Layer | Fastify | Express, Hono |

### Infrastructure

| Component | Recommended | Alternatives |
|-----------|-------------|--------------|
| Container | Docker | Podman |
| Orchestration | Docker Compose (dev) | Kubernetes (prod) |
| Secrets | Docker Secrets | Vault, AWS Secrets |
| Monitoring | Prometheus + Grafana | Datadog, New Relic |
| Logging | Pino + Loki | Winston + ELK |

---

## Appendix B: Example Persona Library

### Finance Domain
- **CFO**: Overall financial oversight
- **Tax Manager**: Tax planning and compliance
- **Investment Specialist**: Portfolio management
- **Budget Tracker**: Daily expense tracking

### Medical Domain
- **Medical Executive**: Health oversight
- **Appointment Coordinator**: Scheduling and reminders
- **Prescription Manager**: Medication tracking
- **Insurance Specialist**: Claims and coverage

### Household Domain
- **Household Manager**: General operations
- **Grocery Planner**: Food and supplies
- **Maintenance Coordinator**: Home upkeep
- **Vehicle Manager**: Car maintenance

### Administrative Domain
- **Document Manager**: File organization
- **Calendar Coordinator**: Scheduling
- **Travel Planner**: Trip coordination
- **Subscription Manager**: Recurring services

---

## Appendix C: Glossary

| Term | Definition |
|------|------------|
| **Agent** | An autonomous entity with a defined persona that executes tasks |
| **Persona** | The configuration defining an agent's identity, capabilities, and behavior |
| **Task** | A unit of work assigned to an agent |
| **Tool** | A capability an agent can use to interact with external systems |
| **Meeting** | A coordination session between multiple agents |
| **Delegation** | The act of an agent assigning a task to another agent |
| **Context** | The accumulated knowledge and state an agent uses for decisions |
| **Schedule** | A time-based or event-based trigger for agent actions |

---

*Document Version: 1.0*
*Last Updated: 2024*