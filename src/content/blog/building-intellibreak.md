---
title: "Building IntelliBreak: Architecture Decisions and Lessons Learned"
description: "A technical retrospective on building a full-stack wellbeing application with Flutter, FastAPI, and machine learning experiments."
pubDate: 2024-03-10
updatedDate: 2024-03-15
tags: ["flutter", "fastapi", "postgresql", "machine-learning", "architecture"]
draft: false
---

# Building IntelliBreak: Architecture Decisions and Lessons Learned

IntelliBreak started as a simple idea — a tool to remind knowledge workers to take breaks. It evolved into a full-stack system with behavior analysis and ML-driven recommendations. Here's what I learned building it.

## The Problem

Remote work erased the natural boundaries between "working" and "not working." People skip breaks, work longer hours, and burn out. Existing tools were either too simple (static timers) or too invasive (screen monitoring).

## Architecture Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Flutter   │────▶│   FastAPI   │────▶│ PostgreSQL  │
│   Client    │     │   Backend   │     │  Database   │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ ML Pipeline │
                    │ (Python)    │
                    └─────────────┘
```

### Technology Choices

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Frontend | Flutter | Cross-platform, single codebase, performant |
| Backend | FastAPI | Async, automatic OpenAPI docs, type safety |
| Database | PostgreSQL | Relational integrity, JSONB for flexible schemas |
| ML | scikit-learn + pandas | Fast iteration, sufficient for tabular data |

## Key Decisions

### 1. Event-Driven State Sync

Instead of polling, the client sends structured events (work_start, break_taken, idle_detected). The server processes these in real-time and pushes recommendations via WebSocket.

```python
# Simplified event model
class WorkEvent(BaseModel):
    user_id: UUID
    event_type: Literal["work_start", "break_taken", "idle", "focus_lost"]
    timestamp: datetime
    metadata: dict = {}
```

### 2. ML Feature Engineering

The model predicts optimal break timing based on:
- Session duration and intensity (keystrokes/min, context switches)
- Historical break compliance
- Time of day / circadian patterns
- Self-reported fatigue (1-5 scale, optional)

### 3. Privacy by Design

No screen recording. No keylogging. Only aggregate metrics the user explicitly consents to share.

## What Worked Well

- **FastAPI + Pydantic** — caught integration bugs at compile time
- **Flutter's hot reload** — UI iteration was genuinely fast
- **PostgreSQL JSONB** — flexible event storage without schema migrations
- **Docker Compose** — identical dev/staging/prod environments

## What I'd Do Differently

1. **Start with a simpler ML baseline** — rule-based recommendations would have validated the product faster
2. **Invest in observability earlier** — distributed tracing would have saved debugging time
3. **Separate the ML service sooner** — coupling it to the API made deployments fragile

## Current Status

The core loop works: track → analyze → recommend. The ML model shows promise (MAE ~12 min on break timing), but needs more diverse training data.

Next steps: mobile notifications, team dashboards, and a proper A/B test framework.

---

*Building this taught me more about system design than any tutorial. The code is on GitHub if you want to dig deeper.*