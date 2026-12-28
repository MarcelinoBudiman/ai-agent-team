# AI Agent Team (`ai-agent-team`)

> Turn **1 prompt** into a **5-agent parallel engineering team** (Researcher, Architect, Coder, Reviewer, QA Tester) inside Claude Code, Cursor, Antigravity, Windsurf, or Codex — **100% free, zero extra subscriptions.**

```text
                        ┌─────────────────────┐
                        │      1 PROMPT       │
                        └──────────┬──────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │     01 · RESEARCHER         │
                    │  Docs, APIs & real data     │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │     02 · ARCHITECT          │
                    │  File tree, schema, spec    │
                    └──────────────┬──────────────┘
                                   │
              ┌────────────────────┴────────────────────┐
              ▼                                         ▼
┌───────────────────────────┐             ┌───────────────────────────┐
│        03 · CODER         │────────────▶│       04 · REVIEWER       │
│  Builds modules from spec │  Live diff  │  Catches bugs & edge cases│
└─────────────┬─────────────┘             └─────────────┬─────────────┘
              └────────────────────┬────────────────────┘
                                   ▼
                    ┌─────────────────────────────┐
                    │       05 · QA TESTER        │
                    │  Build, lint & e2e verify   │
                    └─────────────────────────────┘
```

## Why 5 Agents Beat 1 Chat Window

Asking a single AI thread to research, design, code, review, and test in one pass causes context drift, hallucinated APIs, and endless manual revisions. Splitting the job into **5 isolated roles with explicit handoff contracts** produces cleaner architecture, catches bugs *during* implementation, and verifies the build before you ever touch the output.

## Quick Install

### Claude Code / Antigravity / Codex (Skills Directory)
```bash
git clone https://github.com/MarcelinoBudiman/ai-agent-team.git
cp ai-agent-team/SKILL.md ~/.agents/skills/ai-agent-team/SKILL.md
```

### Cursor / Windsurf (Project Rules)
```bash
mkdir -p .cursor/rules
cp ai-agent-team/SKILL.md .cursor/rules/ai-agent-team.mdc
```

### Web Chat (ChatGPT, Claude, Gemini — Zero Setup)
Open [`prompts/team-prompt.md`](./prompts/team-prompt.md), copy the prompt, replace `[YOUR_TASK]`, and paste it into any AI chat.

## What's Included

- **`SKILL.md`** — Full 5-agent orchestrator skill with role boundaries, parallel execution rules (`Coder || Reviewer`), and hard QA exit gates.
- **`prompts/team-prompt.md`** — Single-file copy-paste orchestrator prompt for web-based AI tools.

## License

MIT © 2026 [Marcelino Budiman](https://github.com/MarcelinoBudiman)
