# Example: the same question at four levels

This is an illustrative example that shows how each level changes an answer. Replies from your AI tool will differ in wording. The word counts are for this one example only.

---

**You:** Why is the build failing?

### off (normal answer, 27 words)

> It looks like the build is failing because the `dotenv` package isn't installed. You can fix this by running `npm install dotenv` and then re-running the build.

### lite

> Build fails because `dotenv` isn't installed. Run `npm install dotenv`, then rebuild.

Same sentences, minus the warm-up. Good for explanations and learning.

### lean (the default)

> `dotenv` missing → `npm install dotenv`, rebuild.

Fragments are fine. Good for coding and debugging.

### ultra (5 words)

> ✗ `dotenv` → `npm install dotenv` → rebuild

Keywords and arrows. Good when you know the codebase and only want the next step.

---

## What stayed the same at every level

- The package name: `dotenv`
- The exact command: `npm install dotenv` (not shortened to `npm i`)
- The next step: rebuild

## What got cut

- "It looks like"
- "You can fix this by"
- "and then re-running"
- Articles and filler

How much you save on your own work depends on what you ask. Short factual questions shrink a lot. Questions that need a warning, a list of numbers or an explanation shrink less, because those parts are kept.

## A second question, with `/lean auto`

**You:** Why does React re-render when I update state?

Auto mode sees an explanation and uses **lite**:

> Updating state tells React the data behind the component changed. React runs the component again to get the new output, compares it with the last one, and updates only what changed on the page.

**You:** OK, my `useEffect` runs twice in dev. Fix?

Auto mode sees a debugging question and uses **lean**:

> Expected in React 18+ Strict Mode (dev only). Not a bug. Make the effect safe to run twice: return a cleanup function.
