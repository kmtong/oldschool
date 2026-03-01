# Time Tracking

**Project**: [Feature Name]
**Started**: 2026-03-01T14:00:00Z
**Last Updated**: 2026-03-01T18:30:00Z

## Overview

| Metric | Value |
|--------|-------|
| Total Estimated | 3h 15m |
| Total Actual | 3h 30m |
| Variance | +15m (+4.8%) |
| Status | In Progress |

## Agent Time Log

| Phase | Agent | Estimated | Actual | Start | End | Variance | Status |
|-------|-------|-----------|--------|-------|-----|----------|--------|
| Requirements | @business-analyst | 30m | 25m | 14:00 | 14:25 | -5m | Complete |
| Architecture | @architect | 45m | 50m | 14:30 | 15:20 | +5m | Complete |
| Implementation | @developer | 2h | 2h15m | 15:30 | 17:45 | +15m | Complete |
| QA | @qa-tester | 1h | 45m | 17:45 | 18:30 | -15m | In Progress |

## Variance Analysis

| Phase | Variance | Reason |
|-------|----------|--------|
| Requirements | -5m | BA had clear requirements, less back-and-forth |
| Architecture | +5m | Needed additional API design iterations |
| Implementation | +15m | Unforeseen complexity in auth module |
| QA | -15m | Tests passed on first run, no rework |

## Phase Details

### Requirements Phase
- **Agent**: @business-analyst
- **Started**: 2026-03-01T14:00:00Z
- **Completed**: 2026-03-01T14:25:00Z
- **Duration**: 25 minutes
- **Deliverables**: 
  - requirements/user-stories.md
  - requirements/acceptance-criteria.md
- **Notes**: 3 user stories, 12 acceptance criteria defined

### Architecture Phase
- **Agent**: @architect
- **Started**: 2026-03-01T14:30:00Z
- **Completed**: 2026-03-01T15:20:00Z
- **Duration**: 50 minutes
- **Deliverables**:
  - architecture/system-design.md
  - architecture/api-contracts.md
  - architecture/tech-decisions.md
- **Notes**: 5 components designed, 3 ADRs created

### Implementation Phase
- **Agent**: @developer
- **Started**: 2026-03-01T15:30:00Z
- **Completed**: 2026-03-01T17:45:00Z
- **Duration**: 2h 15m
- **Deliverables**:
  - src/auth/*
  - tests/unit/auth/*
- **Notes**: Auth module took longer due to password validation complexity

### QA Phase
- **Agent**: @qa-tester
- **Started**: 2026-03-01T17:45:00Z
- **Completed**: 
- **Duration**: 45m (in progress)
- **Deliverables**:
  - reports/test-plan.md
  - tests/e2e/auth.spec.ts
- **Notes**: Running e2e tests

---

## How to Update

Each agent MUST update this file when they complete their phase.

### Template for New Phase

```markdown
### [Phase Name] Phase
- **Agent**: @[agent-name]
- **Started**: YYYY-MM-DDTHH:MM:SSZ
- **Completed**: YYYY-MM-DDTHH:MM:SSZ
- **Duration**: [actual time]
- **Deliverables**:
  - [file 1]
  - [file 2]
- **Notes**: [any relevant notes]
```

### Updating the Summary Table

After each phase completes:
1. Add row to Agent Time Log
2. Calculate new totals
3. Update variance analysis
4. Update Last Updated timestamp
