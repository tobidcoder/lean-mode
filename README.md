# ✂️ lean-mode

**Shorter answers at three levels that never cut code, numbers or warnings.**

A skill for Claude (Claude Code, Claude.ai and the API). One `SKILL.md`, no API keys.

## Install

**Claude Code**
```bash
npx skills add tobidcoder/lean-mode
```

**Manual**
```bash
git clone https://github.com/tobidcoder/lean-mode ~/.claude/skills/lean-mode
```

**Claude.ai:** download this repo as a zip and upload it under Settings → Capabilities → Skills.

## Why this one

- Three levels: lite, lean and ultra
- Code, numbers, paths and warnings stay exact
- Switches itself off for emails, docs and commit messages

## See it work

| Level | "Why is the build failing?" |
|---|---|
| off | It looks like the build is failing because the `dotenv` package isn't installed. You can fix this by running `npm install dotenv` and then re-running the build. |
| lite | Build fails because `dotenv` isn't installed. Run `npm install dotenv`, then rebuild. |
| lean | `dotenv` missing → `npm install dotenv`, rebuild. |
| ultra | ✗ `dotenv` → `npm i dotenv` → rebuild |

## Try it

```
/lean
/lean ultra
/lean lite
/lean off
```

## License

MIT
