Loop: (max 5 iterations)

run `codex review` in the background against the outstanding changes.
Use your judgement to choose what to run, but if unsure ask the user:
use flag `--uncommitted` if there are uncommitted changes.
use flag `--base main` if everything is committed on a feature branch
if reviewing the entire codebase, can provide custom instructions like:
`codex review "Review the entire codebase for bugs and risky code"`

Fix reasonable issues uncovered by the review. Avoid fixing unlikely or improbable issues if the fix increases code complexity. Simple fixes are always welcome.
Then, run the review again and fix issues until there are no more reasonable issues to fix. 
You may pause and ask for input from me at any time if you are unsure if you should fix something.

After all the review rounds, summarize to the user the issues uncovered, fixed, and ignored.