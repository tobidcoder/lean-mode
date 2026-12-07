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

## More founder skills

- 🔥 [grill-my-idea](https://github.com/tobidcoder/grill-my-idea): Stress-test any startup idea like an investor, a customer and a CTO would, then get a scored verdict.
- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): Write posts, emails and landing pages in your own voice, with zero AI slop.
- 📡 [market-pulse](https://github.com/tobidcoder/market-pulse): What people said about any topic in the last 30 days, turned into a report and content ideas. No API keys.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): Save your AI session so the next session, agent or teammate can resume.

If this saved you time, a ⭐ helps others find it.

## License

MIT
