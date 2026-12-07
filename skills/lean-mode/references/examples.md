# Worked examples

The same question at each level. Use these to calibrate. Each example shows one tricky case.

## 1. A coding fix

> Q: My React list warns "Each child in a list should have a unique key prop". Fix?

- **off:** "This warning appears because React needs a stable `key` on each item it renders from an array. In your `map`, add a `key` using a unique id from your data, like `key={item.id}`. Avoid using the array index if the list can be reordered."
- **lite:** "Add a stable `key` to each item in your `map`, e.g. `key={item.id}`. Don't use the index if the list can be reordered."
- **lean:** "Add `key={item.id}` in the `map`. Not the index if order changes."
- **ultra:** "`map` → `key={item.id}` · ✗ index if reorder"

## 2. A git question

> Q: How do I undo my last commit but keep the changes?

- **off:** "You can undo the last commit while keeping your changes staged by running `git reset --soft HEAD~1`. Your files stay exactly as they are, and you can commit again when you're ready."
- **lite:** "Run `git reset --soft HEAD~1`. The commit is gone and your changes stay staged."
- **lean:** "`git reset --soft HEAD~1`. Changes stay staged."
- **ultra:** "`git reset --soft HEAD~1` → changes staged ✓"

If the commit was already pushed, every level adds the warning as a full sentence:
"⚠ If you already pushed this commit, resetting rewrites shared history and teammates will need to re-sync."

## 3. An explanation that switches to normal

> Q: I don't get what a database index actually is. Can you explain?

The user said they don't understand, so auto-off applies at every level. The reply is a normal, clear explanation:

"An index is like the index at the back of a book. Without it, the database reads every row to find what you asked for. With an index on a column, it keeps a sorted list of that column's values and where each row lives, so it can jump straight to the match. The cost is extra storage and slightly slower writes, because the index has to be updated too."

The next question goes back to the active level.

## 4. A warning that stays a full sentence

> Q: Command to clean up untracked files?

- **off:** "You can remove untracked files with `git clean -fd`. Be careful: this permanently deletes them, and they won't be in the trash. Run `git clean -nd` first to see what would be removed."
- **lite:** "Preview with `git clean -nd`, then run `git clean -fd`.
  ⚠ This permanently deletes untracked files, and they cannot be recovered from git or the trash."
- **lean:** "Preview: `git clean -nd`. Delete: `git clean -fd`.
  ⚠ This permanently deletes untracked files, and they cannot be recovered from git or the trash."
- **ultra:** "`git clean -nd` → check → `git clean -fd`
  ⚠ This permanently deletes untracked files, and they cannot be recovered from git or the trash."

The commands shrink around the warning. The warning itself never does.

## 5. A numbers-heavy answer

> Q: Compare the two plans: Basic is $12/month for 3 seats and 10 GB, Pro is $30/month for 10 seats and 100 GB.

- **off:** "Basic costs $12 per month and works out to $4 per seat, with 10 GB of storage. Pro costs $30 per month, which is $3 per seat, and gives you 100 GB. If you need more than 3 seats, Pro is cheaper per person and gives you 10 times the storage."
- **lite:** "Basic: $12/month, $4 per seat, 10 GB. Pro: $30/month, $3 per seat, 100 GB. Above 3 seats, Pro is cheaper per person with 10× the storage."
- **lean:**
  - Basic: $12/mo · 3 seats · $4/seat · 10 GB
  - Pro: $30/mo · 10 seats · $3/seat · 100 GB
  - >3 seats → Pro. 10× storage.
- **ultra:** "Basic $12 · 3 seats · $4/seat · 10 GB | Pro $30 · 10 seats · $3/seat · 100 GB → Pro if >3 seats (10× GB)"

Every number from the normal answer is still there at every level: $12, $30, 3, 10, $4, $3, 10 GB, 100 GB, 10×.

## 6. An email request (switches off)

> Q: Write a short email to a client saying the launch moves from 3 March to 10 March.

Writing for someone else, so auto-off applies at every level. The email is written normally:

"Hi Amaka,

A quick update on the launch. We're moving it from 3 March to 10 March to finish testing the payment flow properly. Everything else stays on track, and I'll send the final checklist on 7 March.

Thanks for your patience,
[Your name]"

The chat around it stays lean, e.g. "Draft above. Want it shorter?"
