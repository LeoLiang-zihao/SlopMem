# SlopMem Agent Instructions

## Product Intent

SlopMem is a low-friction 21-day review tracker for coding interviews, system design, and CS fundamentals.

The product should stay fast to use:

- New items are recorded only after the user has already learned them.
- Daily review is the primary workflow.
- Review actions should stay simple: `Pass` / `Fail`.
- Do not add complex grading, attempt tracking, or required long-form notes unless explicitly requested.

## Canonical UI Reference

The source of truth for visual design is:

```text
design/Recall.html
```

Before implementing or changing any UI:

1. Read the relevant section of `design/Recall.html`.
2. Reuse the CSS variables, typography, spacing, colors, borders, rules, shadows, and interaction patterns from that file.
3. Do not invent a separate design language unless the reference is missing the needed case.
4. Match the reference's product feel: dense, quiet, fast to scan, and centered on today's review queue.
5. Preserve keyboard-first behavior where shown in the reference. Keyboard shortcuts are functional requirements, not decorative hints.

If generated UI conflicts with `design/Recall.html`, the design reference wins unless the user explicitly changes the design direction.

## Product Spec

The main implementation spec is:

```text
docs/agent-development-spec.md
```

Use it for:

- data model
- review scheduling
- MVP scope
- page structure
- testing requirements
- development order

## Review Schedule

The fixed review stages are:

```text
1, 3, 7, 14, 21 days
```

Rules:

- Creating an item means the user has already learned it.
- First review is scheduled for the next day.
- `Pass` advances to the next stage.
- Passing Day 21 marks the item as mastered.
- `Fail` restarts the cycle from Day 1, with the next review tomorrow.

## Implementation Bias

Prefer boring, local-first implementation choices:

- desktop app
- local SQLite
- explicit repository/service boundaries
- focused tests around scheduling and persistence
- manual fallback for any agent or link-ingestion failure

Do not let automation block the core manual workflow.
