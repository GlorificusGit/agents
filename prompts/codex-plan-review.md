Loop: (max 5 iterations)

Make sure the plan is saved to a file. Run codex in the background to review it:
`codex exec -s read-only -o <review-file> "Review the implementation plan in <plan-file> against this codebase. Flag bugs, gaps, wrong assumptions, risky steps, and simpler alternatives. Skip nitpicks."`

Update the plan for reasonable issues. Avoid addressing unlikely or improbable issues if it increases complexity. Simple fixes are always welcome.
Then, run the review again until there are no more reasonable issues. In later rounds, append the issues you declined (and why) to the codex prompt so it doesn't re-raise them.
You may pause and ask for input from me at any time if you are unsure if you should address something.

After all the review rounds, summarize to the user the issues uncovered, fixed, and ignored.
