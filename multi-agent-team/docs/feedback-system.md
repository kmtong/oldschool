# Feedback System for Multi-Agent Team

This document describes the feedback mechanism for agents to communicate issues, concerns, and improvements across stages.

> **IMPORTANT**: All timestamps must be in ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ` (e.g., `2026-03-01T14:30:00Z`)

## Key Principle: Stage Verification

**EACH STAGE must verify the PREVIOUS stage's deliverables before proceeding.**

This is NOT optional - it's a mandatory quality gate.

---

## Verification Workflow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MANDATORY STAGE VERIFICATION                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│  │ BA + QA     │ ──▶  │ ARCHITECT    │ ──▶  │ DEVELOPER    │          │
│  │ Requirements│      │ Design       │      │ Implementation   │
│  └──────┬───────┘      └──────┬───────┘      └──────┬───────┘          │
│         │                    │                    │                    │
│         ▼                    ▼                    ▼                    │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│  │ QA validates │      │ Arch verifies│      │ QA tests    │          │
│  │ BA work      │      │ Dev work    │      │ implementation   │
│  └──────┬───────┘      └──────┬───────┘      └──────┬───────┘          │
│         │                    │                    │                    │
│         ▼                    ▼                    ▼                    │
│    [FEEDBACK]          [FEEDBACK]          [FEEDBACK]               │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Feedback Types

| Type | When Created | Example |
|------|--------------|---------|
| `stage-verification` | Verification finds issues | Architect finds code violation |
| `requirements-gap` | QA reviews BA work | Criteria not testable |
| `technical-infeasibility` | Cannot implement as specified | WebSocket not available |
| `design-issue` | Design has problems | API doesn't support feature |
| `bug` | QA finds bugs | Login fails |
| `scope-creep` | Requirement too large | Story should be split |

---

## Feedback Flow Table

| Verifier | Verifies | Creates Feedback To | Must Resolve Before |
|----------|----------|---------------------|---------------------|
| @qa-tester | @business-analyst requirements | @business-analyst | Architecture starts |
| @architect | @business-analyst requirements | @business-analyst | Implementation starts |
| @architect | @developer code | @developer | QA Testing starts |
| @qa-tester | @developer code | @developer | Release |

---

## Feedback Document Structure

All feedback is stored in `team/feedback/` directory:

```
team/
├── feedback/
│   ├── feedback-001.md     # Individual feedback items
│   ├── feedback-002.md
│   └── ...
├── feedback-log.md         # Master log of all feedback
└── feedback-actions.md    # Actions taken in response
```

### Feedback Item Template

```markdown
# Feedback #001

**Created**: 2026-03-01T14:30:00Z
**From**: @[verifier agent]
**To**: @[agent with issue]
**Type**: stage-verification
**Severity**: High
**Status**: Open | Acknowledged | Resolved | Rejected

## Timeline

| Event | Timestamp | Duration |
|-------|-----------|----------|
| Created | 2026-03-01T14:30:00Z | - |
| Acknowledged | 2026-03-01T14:35:00Z | 5m |
| Resolved | 2026-03-01T15:00:00Z | 30m |

## Issue Found
[Description of the problem]

## Evidence
[Code snippets, requirements, etc.]

## Required Action
[What needs to be fixed]

## Related Artifacts
- requirements/user-stories.md (US-003)
- architecture/system-design.md

---

## Response #001.1

**Created**: 2026-03-01T14:35:00Z
**From**: @[responding agent]
**Status**: Acknowledged

**Response Time**: 5m from creation

## Response
[Understanding of the issue]

## Action Taken
[What will be done or why it's rejected]
```

---

## Severity Levels

| Severity | Meaning | Action Required |
|----------|---------|-----------------|
| `critical` | Blocks progress | Must resolve before proceeding |
| `high` | Significant concern | Should address in current iteration |
| `medium` | Improvement suggestion | Consider for next iteration |
| `low` | Minor observation | Document for future reference |

---

## Status Flow

```
┌─────────────────┐
│     OPEN        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│  ACKNOWLEDGED   │────▶│   RESOLVED      │
└─────────────────┘     └─────────────────┘
         │
         ▼
┌─────────────────┐
│   REJECTED      │
└─────────────────┘
```

---

## Agent Feedback Responsibilities

### Team Leader
- Orchestrates parallel execution
- Monitors feedback log
- Mediates conflicts
- Ensures verification happens at each stage
- Escalates to user when needed

### Business Analyst + QA (Requirements)
- **BA** creates requirements
- **QA** reviews for testability
- **QA** creates feedback for gaps
- **BA** addresses feedback
- Repeat until QA approves

### Architect
- Designs solution
- **Verifies developer code** against architecture
- Creates feedback for violations
- Ensures no code proceeds without verification

### Developer
- Implements features
- Waits for architect verification
- Fixes issues flagged in feedback
- Re-submits for verification

### QA Engineer
- Reviews BA requirements for testability
- Tests developer implementation
- Creates bug reports as feedback

---

## Timestamp Requirements

Every update to communication documents MUST include timestamps:

| Document | What to Timestamp | Format |
|----------|-------------------|--------|
| Feedback items | Creation, every response, status change | ISO 8601 |
| Status report | Each phase start/end, milestone | ISO 8601 |
| Meeting notes | Each entry | ISO 8601 |
| All responses | Creation time | ISO 8601 |

---

## Metrics

Track in `team/metrics.md`:

| Metric | Target |
|--------|--------|
| Verification completion rate | 100% |
| Avg feedback resolution time | < 2 turns |
| Critical feedback count | 0 |
| Rejected feedback ratio | < 10% |
