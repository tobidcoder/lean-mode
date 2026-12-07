# Changelog

## 1.1.0

- Skill now lives in `skills/lean-mode/` so installers copy only the skill, not the README and images.
- New commands: `/lean status` (one line: current level) and `/lean auto` (lean for coding, lite for explanations, off for writing for others).
- Clear rule that Lean Mode only shortens chat replies, never the files it writes or edits.
- "Always use lean" now offers to add one line to `CLAUDE.md` or `AGENTS.md` instead of assuming the setting persists.
- More trigger phrases: "too long", "tl;dr mode", "shorter answers".
- Commands are never shortened, even at ultra (`npm install` stays `npm install`).
- Worked examples moved to `references/examples.md`: a coding fix, a git question, an explanation, a warning, a numbers-heavy answer and an email.
- One-line installers for Mac, Linux and Windows that install into Claude Code, Codex, Cursor, OpenCode, Antigravity, Gemini CLI, GitHub Copilot and Windsurf.
- Illustrative examples in `examples/`.

## 1.0.0

- First release: three levels (lite, lean, ultra), protected content and auto-off for writing meant for other people.
