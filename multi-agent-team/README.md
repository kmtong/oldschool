# Multi-Agent Team for OpenCode

A 5-role development team simulation system for OpenCode AI.

## Quick Start

1. **Copy configuration** to OpenCode config directory:
   ```bash
   cp -r agent/ ~/.config/opencode/
   cp opencode.json ~/.config/opencode/opencode.json
   ```

2. **Start a development session**:
   ```
   @team-leader: Build a user authentication system with login/logout
   ```

## Team Roles

| Role | Agent | Deliverables |
|------|-------|--------------|
| Orchestrator | `@team-leader` | Sprint plan, task assignments, status reports |
| Requirements | `@business-analyst` | User stories, acceptance criteria |
| Architecture | `@architect` | System design, API contracts, ADRs |
| Implementation | `@developer` | Source code, unit tests |
| Quality | `@qa-tester` | E2E tests, test results, bug reports |

## Folder Structure

```
project/
├── team/                      # Team Leader
│   ├── sprint-plan.md
│   ├── task-assignments.md
│   └── status-report.md
├── requirements/              # Business Analyst
│   ├── user-stories.md
│   ├── acceptance-criteria.md
│   └── glossary.md
├── architecture/              # Architect
│   ├── system-design.md
│   ├── component-diagram.md
│   └── api-contracts.md
├── src/                      # Developer
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── docs/api/
└── reports/                  # QA
    ├── test-results.md
    └── bug-reports.md
```

## How It Works

### Sequential Pipeline

```
User Request
     │
     ▼
@team-leader (orchestrates)
     │
     ├─▶ @business-analyst ──▶ requirements/
     │
     ├─▶ @architect ──────────▶ architecture/
     │
     ├─▶ @developer ─────────▶ src/, tests/
     │
     └─▶ @qa-tester ──────────▶ reports/
```

### Parallel Execution

For independent tasks, agents can run in parallel:

```
@team-leader
     │
     ├─▶ @business-analyst (gather requirements)
     │
     └─▶ @architect (initial design - can start immediately)
```

## Configuration

### Agent Permissions

- **team-leader**: Can task all agents (budget: 20)
- **business-analyst**: Cannot task other agents (budget: 0)
- **architect**: Cannot task other agents (budget: 0)
- **developer**: Can task qa-tester (budget: 2)
- **qa-tester**: Cannot task other agents (budget: 0)

### Session Persistence

Each agent's session continues to the next role, so context is preserved:

```typescript
// Team Leader orchestrates the workflow
const baSession = await task({
  subagent: "business-analyst",
  prompt: "Create requirements for: [task]"
});

// Architect sees BA's work
const archSession = await task({
  session_id: baSession.session_id,
  subagent: "architect",
  prompt: "Design solution based on requirements/"
});

// Developer sees BA + Architect work
const devSession = await task({
  session_id: archSession.session_id,
  subagent: "developer",
  prompt: "Implement based on architecture/"
});
```

## Examples

### Example 1: New Feature

```
> @team-leader: Add user profile management with avatar upload

[Team Leader creates sprint plan, then delegates...]
```

### Example 2: Bug Fix

```
> @team-leader: Fix the login timeout issue

[Team Leader delegates to appropriate roles based on issue type]
```

## Requirements

- OpenCode with subagent delegation support (PR #7756)
- Configured `task_budget` and `level_limit` in opencode.json

## Customization

Edit agent prompts in `agent/` folder to customize:
- Role responsibilities
- Deliverable formats
- Workflow patterns
- Output templates

## References

- [Hermes Multi-Agent System](https://github.com/1ilkhamov/opencode-hermes-multiagent)
- [OpenCode PR #7756 - Subagent Delegation](https://github.com/anomalyco/opencode/pull/7756)
