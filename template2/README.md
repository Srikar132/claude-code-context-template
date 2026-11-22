# Template 2: AGENTS.md workflow

An agent-first project setup. One `AGENTS.md` holds every rule. Each feature gets an approved implementation prompt before any code is written.

## What's inside

```
template2/
├── AGENTS.md              # All rules: role, scope, workflow, architecture, standards, checks
├── CLAUDE.md              # One line: @AGENTS.md (Claude Code imports the same rules)
├── prompts/
│   └── _TEMPLATE.md       # Copy to NNN-feature-name.md for each feature
├── design/
│   └── DESIGN_SYSTEM.md   # Source of truth for look and feel
└── docs/
    └── README.md          # API contracts, specs, other reference material
```

## How to use it

1. Copy the contents into the root of your project.
2. Fill in `AGENTS.md`, top to bottom. Sections 1 to 5 matter most.
3. Fill in `design/DESIGN_SYSTEM.md` before any UI work.
4. Ask your agent for a feature. It writes `prompts/001-<name>.md` and waits for your approval.
5. Approve, and it builds to that prompt, runs the checks, and reports.

## Why a README here?

`AGENTS.md` is written for the agent. This README is for you: what the files are, and what order to fill them in. Delete it from your project once you've set up, if you like.

## Template 1 vs template 2

- **Template 1** splits context across several small files. Good for keeping docs short and focused.
- **Template 2** puts all rules in one `AGENTS.md` and adds an approve-then-build loop. Good for strict, repeatable delivery.
