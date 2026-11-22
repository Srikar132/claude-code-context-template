# Claude Code Context Template

A starter set of context files that keeps Claude Code on track across long sessions. Instead of re-explaining your project in chat, you write it down once and let `CLAUDE.md` point Claude to it.

## Templates

| Template | Approach | Best for |
| -------- | -------- | -------- |
| [`template1/`](./template1) | `CLAUDE.md` index plus six small files in `context/` | Short, focused docs you edit one concern at a time |
| [`template2/`](./template2) | One `AGENTS.md` with all rules, `CLAUDE.md` imports it, plus an approve-then-build `prompts/` loop | Strict, repeatable delivery with a paper trail |

Each template has its own README with its file layout and setup steps.

## How to use

1. Click **Use this template** on GitHub, or download the repo as a ZIP.
2. Copy the contents of the template you want into the root of your project.
3. Replace the `[placeholders]`, starting with the overview and architecture sections.
4. Start Claude Code in your project.

## Why it works

- **Context lives in files, not in chat.** It survives `/clear`, `/compact`, and new sessions.
- **Small, single-purpose files.** Claude reads what it needs, and you edit one concern at a time.
- **A living record.** Each session ends with the next one already briefed.

## Thanks

Thanks to [JavaScript Mastery](https://www.jsmastery.com/) for the inspiration and the learning community that made this possible.

## License

Free to use and adapt for your own projects.
