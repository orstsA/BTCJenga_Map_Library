# LESSONS — operating notes

Each run appends what it learned about the **method**, not about a finding.
Findings go in `findings/<YYYY-MM>.md`. Lessons go here.

Write a lesson when a run learns any of these:
- a source is flaky, slow, moved, or dead (and the better route, if found)
- a better cheap signal for a source (a real feed, a git path, a JSON field)
- a false-positive pattern (a signal that changes but means nothing)
- a tip-off that paid off, or one that never does
- a token or timing problem and how the run worked around it

Format, one line each:
`YYYY-MM-DD | task | source or topic | what was learned | action taken or proposed`

Task D folds new lines from here into the RUNBOOK each month, then keeps this
file short: it leaves the last two months of lines and removes older ones that
are already in the RUNBOOK.

---

2026-12-29 | setup | whole system | baseline. No lessons yet. | none
