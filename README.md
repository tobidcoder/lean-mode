<p align="center">
  <img src="assets/banner.png" alt="lean-mode: shorter AI answers that keep code, numbers and warnings intact" width="100%">
</p>

<h1 align="center">✂️ lean-mode</h1>

<p align="center">
  <b>Shorter answers that never cut code, numbers or warnings.</b><br>
  Free, open source, one line to install. Works with Claude, Codex, Cursor, OpenCode, Antigravity and more.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-cases">Use cases</a> ·
  <a href="#levels">Levels</a> ·
  <a href="examples/same-question-four-levels.md">Full example</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Why this exists

AI answers are padded. A preamble, the answer, then a recap of the answer, then an offer to help more. You scroll past most of it to find the one command you needed.

Most "be brief" tricks fix the padding but also cut the parts you need: a flag goes missing from a command, a number gets rounded away, a warning about deleting data shrinks to two words. This skill cuts the chatter and leaves the content alone. It also switches itself off when you ask it to write an email.

## See it work

<p align="center"><img src="assets/demo.png" alt="Example: the same answer about a failing build at four levels" width="100%"></p>

**You:** Why is the build failing?

| Level | Answer |
|---|---|
| off | It looks like the build is failing because the `dotenv` package isn't installed. You can fix this by running `npm install dotenv` and then re-running the build. |
| lite | Build fails because `dotenv` isn't installed. Run `npm install dotenv`, then rebuild. |
| lean | `dotenv` missing → `npm install dotenv`, rebuild. |
| ultra | ✗ `dotenv` → `npm install dotenv` → rebuild |

27 words down to 5, and the command is exactly the same in every row.

👉 See [the same question at four levels](examples/same-question-four-levels.md) and [what never gets cut](examples/what-never-gets-cut.md).

## Install

**One line (Mac, Linux, WSL).** Installs into every AI tool it finds on your computer:

```bash
curl -fsSL https://raw.githubusercontent.com/tobidcoder/lean-mode/main/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/tobidcoder/lean-mode/main/install.ps1 | iex
```

**With the skills CLI** (works with 40+ AI coding tools):

```bash
npx skills add tobidcoder/lean-mode
```

Restart your AI tool after installing.

<details>
<summary><b>Install by hand, tool by tool</b></summary>

Download the skill folder once:

```bash
git clone https://github.com/tobidcoder/lean-mode /tmp/lean-mode
```

Then copy `skills/lean-mode` into your tool's skills folder:

| Tool | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` or `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` or `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.agents/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` | `.windsurf/skills/` |

Example for Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R /tmp/lean-mode/skills/lean-mode ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [lean-mode.zip](https://github.com/tobidcoder/lean-mode/releases/latest/download/lean-mode.zip) and upload it under **Settings → Capabilities → Skills**.

**ChatGPT, Gemini or any other chat AI:** open [`skills/lean-mode/SKILL.md`](skills/lean-mode/SKILL.md), copy all of it, and paste it into a Project's instructions (or the start of a chat). Then say "/lean".

</details>

## How to use it

You don't need to remember a command. "Be brief" or "shorter answers please" turns it on. Or type:

```
/lean          turn on (default level: lean)
/lean ultra    shortest: keywords and arrows
/lean lite     normal sentences, no padding
/lean off      back to normal
/lean status   one line: which level is on
/lean auto     picks the level for each question
```

| Tool | You can also type |
|---|---|
| Claude Code | `/lean-mode` |
| Codex | `$lean-mode` |
| Cursor, OpenCode, Antigravity, Gemini CLI | "use lean-mode" |

`/lean auto` uses **lean** for coding and debugging, **lite** for explanations, and turns itself **off** when you ask it to write something for other people.

## Use cases

- 💻 **Long coding sessions:** less scrolling between the code you asked for and the next step.
- 🐞 **Debugging:** the cause and the fix first, the error message quoted in full.
- 📱 **Reading on a phone:** answers that fit on one screen.
- ⏱️ **Busy founders:** the answer in the first line, the reasons only if you want them.
- 📂 **Reviewing many files:** one line per file instead of a paragraph each.
- 🔋 **Saving tokens and usage limits:** fewer words out means you hit your plan's limits later.
- 🎓 **Learning something new:** `/lean lite` keeps full sentences, just without the filler.
- ⌨️ **Quick git and terminal help:** the exact command, with any warning still in full.
- 🤝 **Pair programming:** short replies you can read out loud without losing your place.
- ✉️ **Writing for others:** ask for an email, post or README and it switches to normal prose for that reply, then back.
- 👥 **Team settings:** add one line to `AGENTS.md` or `CLAUDE.md` so everyone on the project gets the same level.

## Levels

| Level | Style | Best for |
|---|---|---|
| **lite** | Normal sentences. No preamble, no recap. | Explanations, learning |
| **lean** (default) | Fragments are fine. Bullets over paragraphs. | Coding, debugging |
| **ultra** | Keywords, arrows and symbols. One line per idea. | Quick fixes in code you know well |
| **auto** | Picks lite, lean or off for each question. | Mixed work |

## What never gets cut

At every level, these stay exactly as they would in a normal answer:

- Code blocks, file paths, commands, flags, config and URLs
- Numbers, versions, dates, money, units and percentages
- Error messages quoted from your tools
- Warnings about data loss, security, cost or anything you can't undo, always as a full sentence starting with ⚠
- Step order, kept as a numbered list
- Anything written into a file. Lean Mode changes the chat, never your code, comments or docs.

See [what never gets cut](examples/what-never-gets-cut.md) for a full example.

## When it switches itself off

For one reply, then it goes back to your level:

- Emails, messages, posts, docs, READMEs, commit messages and PR descriptions
- When you say you don't understand something and need it explained
- Personal or sensitive conversations
- When you ask to "explain more" or "walk me through it"

## FAQ

**Is it free?** Yes. MIT licensed. No account, no API key, no tracking.

**Does it lower the quality of answers?** It changes the length, not the thinking. The rule inside the skill is simple: if a shorter answer would be less clear, choose clarity.

**Does it cut code?** No. Code, commands and file contents are never shortened. Files it writes or edits use your project's normal style.

**How much does it save?** It depends on what you ask. In the example above, the reply went from 27 words to 5. Answers with warnings, numbers or code shrink less, because those parts are kept in full.

**Does it stay on forever?** It stays on for the conversation. To keep it on for a project, say "always use lean" and it offers to add one line to your `CLAUDE.md` or `AGENTS.md`.

**Does it work in ChatGPT or Claude.ai?** Yes. Upload the zip to Claude.ai, or paste `SKILL.md` into a ChatGPT Project's instructions. See the install section.

## More free founder skills

- 🔥 [grill-my-idea](https://github.com/tobidcoder/grill-my-idea): an investor, a customer and a CTO question your idea, then score it.
- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): posts and emails in your own voice, none of the AI tone.
- 📡 [market-pulse](https://github.com/tobidcoder/market-pulse): what people said about any topic in the last 30 days. No API keys.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): never lose a long AI session again.

## Help it reach more founders

If it saved you some scrolling, a ⭐ helps other founders find it. Sharing it with one founder friend helps even more.

Found an answer it cut too much? [Open an issue](https://github.com/tobidcoder/lean-mode/issues) with the question and the reply.

## License

[MIT](LICENSE) · Made by [Tobiloba Odejinmi](https://tobilobaodejinmi.com)
