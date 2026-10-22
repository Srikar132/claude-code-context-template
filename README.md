# Claude Code Context Template

A starter set of context files that keeps Claude Code on track across long sessions. Instead of re-explaining your project in chat, you write it down once and let `CLAUDE.md` point Claude to it.

## What's inside

```
template1/
├── CLAUDE.md                    # Index: tells Claude what to read, and in what order
└── context/
    ├── project-overview.md      # What you're building, goals, scope
    ├── architecture.md          # Stack, system boundaries, storage, invariants
    ├── ui-context.md            # Theme, colors, typography, component conventions
    ├── code-standards.md        # Implementation rules and conventions
    ├── ai-workflow-rules.md     # How to scope, split, and deliver work
    └── progress-tracker.md      # Current phase, done / next, open questions
```

Every file is a skeleton with `[placeholders]`. Replace them with your project's details.

## How to use it

1. Click **Use this template** on GitHub, or download the repo as a ZIP.
2. Copy `template1/CLAUDE.md` and `template1/context/` into the root of your project.
3. Fill in the placeholders, starting with `project-overview.md` and `architecture.md`.
4. Start Claude Code in your project. `CLAUDE.md` is loaded automatically and sends Claude to the context files.
5. Keep `progress-tracker.md` current. It's what lets you resume work in a fresh session.

## Why it works

- **Context lives in files, not in chat.** It survives `/clear`, `/compact`, and new sessions.
- **Small, single-purpose files.** Claude reads what it needs, and you edit one concern at a time.
- **A living tracker.** Each session ends with the next one already briefed.

## Thanks

Thanks to [JavaScript Mastery](https://www.jsmastery.com/) for the inspiration and the learning community that made this possible.

## License

Free to use and adapt for your own projects.
