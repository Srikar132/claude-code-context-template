# Template 1: Context files

Keeps Claude Code on track by moving project knowledge out of chat and into small Markdown files. `CLAUDE.md` is the index and tells Claude what to read, and in what order.

## What's inside

```
template1/
├── CLAUDE.md                    # Index: reading order and update rules
└── context/
    ├── project-overview.md      # What you're building, goals, scope
    ├── architecture.md          # Stack, system boundaries, storage, invariants
    ├── ui-context.md            # Theme, colors, typography, component conventions
    ├── code-standards.md        # Implementation rules and conventions
    ├── ai-workflow-rules.md     # How to scope, split, and deliver work
    └── progress-tracker.md      # Current phase, done / next, open questions
```

## How to use it

1. Copy `CLAUDE.md` and `context/` into the root of your project.
2. Replace the `[placeholders]`, starting with `project-overview.md` and `architecture.md`.
3. Start Claude Code. `CLAUDE.md` sends Claude to the context files.
4. Keep `progress-tracker.md` current so you can resume in a fresh session.

## Why a README here?

`CLAUDE.md` is written for Claude. This README is for you: what the files are and what order to fill them in. Delete it from your project once you've set up, if you like.
