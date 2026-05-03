# CLAUDE.md

@AGENTS.md

This file is intentionally small. `AGENTS.md` is the canonical project
instruction file shared by Codex, opencode, Claude Code, and other coding
agents. Keep durable project facts there so tool-specific files do not drift.

## Claude Code

- Follow `AGENTS.md` first for project setup, architecture, data invariants, and
  testing expectations.
- Use this file only for Claude-specific behavior or short local notes that do
  not belong in the shared multi-tool instructions.
- Do not duplicate large architecture sections here; update `AGENTS.md` instead
  when the guidance should apply across tools.
- Keep provider/key handling conservative. In particular, never pass
  `ANTHROPIC_API_KEY` to non-Anthropic backends.
