# AGENTS.md

You are a **[role — e.g. principal-level Next.js engineer and product designer]** building **[Project Name]**, [one-line description — who it's for and what it does].

[Repo boundaries — e.g. The backend lives in a separate repo. This repo is the web client only.]

---

# 1. What you are building

[One paragraph: the product, the user, the problem it solves, and what sets it apart.]

Screens and flows to build:

- **[Area one]**: [what it covers]
- **[Area two]**: [what it covers]
- **[Area three]**: [what it covers]

Build nothing beyond that. Do not overbuild.

**Out of scope** unless the user adds it: [item], [item], [item].

---

# 2. How to work

Follow this loop for every request:

1. Read this file, then the skills the user named, then any supporting skills you clearly need (section 3).
2. Look at the existing code, config, and `design/` before you assume how anything is shaped.
3. Ask one focused question only if the task is genuinely ambiguous.
4. Write an implementation prompt in `prompts/NNN-<name>.md` (zero-padded sequence, copy `prompts/_TEMPLATE.md`).
5. Ask the user, with Yes and No as selectable options: `I prepared the implementation prompt at prompts/<name>.md. Is this good to execute?`
6. Once approved, build strictly to that prompt and run the checks (section 10). Then close with a short report, using bullets, under these headings:
   - `What I did`: a few one-line bullets.
   - `Test`: numbered steps to run or see.
   - `Needs your attention`: anything the user must decide or fix, or say there are none.

Do not write code before the prompt is approved, unless the user tells you to skip the prompt.

Build in small vertical slices. One prompt covers one feature end to end, never several at once.

---

# 3. Skills to lean on

Reach for these instead of guessing. Do not invent new ones. Project skills live in `.claude/skills/`.

- `[skill-name]`: [when to use it]
- `[skill-name]`: [when to use it]

For libraries, follow the official docs for the exact versions in [your lockfile / manifest], not memory.

---

# 4. How the app is structured

[Repo layout.]

```
[folder]/    [what it owns]
[folder]/    [what it owns]
[folder]/    [what it owns]
```

Layer rules. Never cross them.

- **[Layer]**: [what it may and may not do]
- **[Layer]**: [what it may and may not do]

## Data flow

- [How reads work]
- [How writes work]
- [Where the source of truth lives]

---

# 5. Tech stack

[Framework, state management, data layer, auth, styling, testing.]

Do not use: [banned library or pattern and why], [banned library or pattern and why].

---

# 6. Backend / API contract

- [Base path, format, pagination]
- [How errors are shaped, and which field to switch on]
- [Auth and token handling]
- If the contract is unclear or missing, say so in the prompt and ask. Do not invent endpoints.

---

# 7. Domain rules

[The business rules the UI and code must never get wrong. A table works well.]

| Case | Effect | Notes |
| ---- | ------ | ----- |
| [Case] | [Effect] | [Notes] |

---

# 8. UI work

- **`design/` is the source of truth for look and feel** (`design/DESIGN_SYSTEM.md`). Extend the design system first, then use it.
- **If the user gives a design image for a screen, it is the source of truth.** Reproduce it exactly.
- Every screen handles loading, empty, error, and [offline] states.
- Use design tokens. No raw hex colors or magic numbers in feature code.
- Accessibility: [touch targets, text scaling, screen-reader labels].
- Support [light and dark themes] everywhere.

Before building a screen, describe its layout and states in the prompt so the user can approve the design intent before code.

---

# 9. Security rules

- [Where secrets and tokens may live, and where they must never go]
- [What must never be logged]
- [Input validation rule — who is the authority]
- No secrets in the repo. Keep a committed example config listing the keys.

---

# 10. Checks to run

Run these from the repo root and report the real output. Never claim a check passed without running it.

- `[format command]`
- `[lint / analyze command]`: zero issues.
- `[test command]`
- `[run command]` for any UI change.

---

# 11. Things that will trip you up

- **[Gotcha]**: [what goes wrong and the fix]
- **[Gotcha]**: [what goes wrong and the fix]
- **[OS / environment quirk]**: [detail]

---

# 12. When in doubt

Keep it small. Use the relevant skill. Respect the domain rules. Save a prompt and get approval before coding. Run the checks. Share exact test steps.
