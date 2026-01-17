# Life Management Agentic System

## Project Overview
A proactive life management system orchestrating autonomous agents for finance, medical, household, and other life bureaucracy tasks. Built on Python backend with Temporal workflows, React TypeScript frontend, and Bun runtime.

## Tech Stack
- **Backend**: Python (agent logic, core services)
- **Orchestration**: Temporal (durable workflows, scheduled tasks)
- **Frontend**: React TypeScript with Bun
- **Agent Framework**: Multi-agent system with hierarchical supervision

## System Architecture

### Core Components

#### 1. Agent Framework (`/backend/agents/`)
- `base_agent.py` - Base agent class with common lifecycle methods
- `supervisor_agent.py` - Agent that monitors and coordinates child agents
- Agent capabilities:
  - Periodic task scheduling via Temporal
  - Event-driven reactions
  - State persistence
  - Inter-agent communication

#### 2. Domain Agents (`/backend/agents/domains/`)
Each domain agent manages a specific life area:
- `finance_agent.py` - Bills, budgets, investments, tax reminders
- `medical_agent.py` - Appointments, prescriptions, health tracking
- `household_agent.py` - Maintenance, utilities, inventory
- (Extensible for more domains)

#### 3. Temporal Workflows (`/backend/workflows/`)
- Durable execution for long-running agent tasks
- Cron schedules for periodic checks (daily, weekly, monthly)
- Workflow patterns:
  - Scheduled monitoring workflows
  - Event-triggered action workflows
  - Multi-step bureaucratic processes

#### 4. Frontend (`/frontend/`)
- Agent dashboard (status, recent actions, upcoming tasks)
- Manual triggers and overrides
- Notification center
- Agent configuration UI

## Agent Behavior Patterns

### Proactive Scheduling
Agents don't wait for user input:
```python
# Example: Finance agent checks bills every week
@workflow.schedule("0 9 * * MON")  # Every Monday at 9am
async def check_upcoming_bills():
    bills = await get_bills_due_next_30_days()
    for bill in bills:
        await notify_user(bill)
        if bill.can_auto_pay:
            await schedule_payment(bill)
```

### State Management
- Each agent maintains state in Temporal workflows
- State persists across restarts
- Historical action log

### Communication
- Agents publish events to shared event bus
- Parent agents subscribe to child agent events
- User notification queue

## Key Technical Patterns

### 1. Agent Lifecycle
```python
class BaseAgent:
    async def initialize()      # Setup, load state
    async def schedule_tasks()  # Register periodic workflows
    async def handle_event()    # React to external events
    async def shutdown()        # Cleanup
```

### 2. Temporal Workflow Structure
```python
@workflow.defn
class AgentWorkflow:
    @workflow.run
    async def run(self, config: AgentConfig):
        # Durable execution
        # Can run for days/weeks/months
        while True:
            await workflow.sleep(config.check_interval)
            await self.execute_checks()
```

### 3. Frontend-Backend Contract
- REST API for manual actions
- WebSocket for real-time agent updates
- GraphQL for complex queries (optional)

## Development Guidelines

### Agent Creation Checklist
1. Extend `BaseAgent` class
2. Define domain-specific state schema
3. Implement periodic check logic
4. Define Temporal workflows
5. Add frontend dashboard component
6. Configure notification preferences

### File Naming
- Agents: `<domain>_agent.py`
- Workflows: `<domain>_workflows.py`
- Frontend components: `<Domain>Dashboard.tsx`

### Testing Strategy
- Unit tests for agent logic
- Temporal workflow testing with test server
- Integration tests for full agent lifecycle

## Configuration
- `/config/agents.yaml` - Agent schedules and thresholds
- `/config/temporal.yaml` - Temporal cluster connection
- Environment variables for secrets (API keys, credentials)

## Next Steps
1. Implement base agent framework
2. Set up Temporal development environment
3. Create first domain agent (Finance)
4. Build minimal dashboard UI
5. Establish notification system
