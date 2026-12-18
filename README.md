# CW Skills

- [`file-structure`](skills/file-structure/SKILL.md): Place JS/TS components, helpers, and server-only files.
- [`implement-review-loop`](skills/implement-review-loop/SKILL.md): Implement, test, and fix changes until an independent reviewer approves. Requires a host that can run a separate read-only reviewer.

## Install

Pick one method per host.

**Standalone (Skills CLI)**
```sh
npx skills add chungweileong94/skills
```

**Codex plugin**
```sh
codex plugin marketplace add chungweileong94/skills --ref main
codex plugin add cw-skills@chungwei
```

**Claude Code plugin**
```text
/plugin marketplace add chungweileong94/skills
/plugin install cw-skills@chungwei
```

## Example prompts

- **Review loop:** “Implement this plan with a review group. Have a separate reviewer check the full diff, fix any findings, and repeat until it passes.”
- **File structure:** “Add an order summary used by both the orders and invoices pages. Where should the shared component, its private helpers, and the server-only query live?”
