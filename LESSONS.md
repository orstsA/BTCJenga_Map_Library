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

2026-12-30 | E | cointelegraph | E caught the Brasil Bitcoin exchange hack that the night sweep's "BTC wallet/protocol" framing passed over; Cointelegraph RSS is the fast signal for exchange/custody hacks | keep E reading Cointelegraph for exchange hacks (signing-interface-compromise), not wallet/protocol only
2026-12-30 | E | t.me/s/investigations | ZachXBT public channel still serves a stale cached copy (Oct 2026) via WebFetch; no fresh signal | rely on The Block / Cointelegraph for same-day theft news; treat the channel as backup only
2026-12-31 | A | web feeds (cache) | WebFetch served stored copies dated ~2026-12-30 for same-day RSS/JSON (Cointelegraph, The Block, mempool, bitview); the 01:53 A run cannot see 31 Dec items | treat A's same-day view as current to the prior day; rely on the 06:37 E catch-up for 31 Dec breaking items
2027-01-01 | D | sec-certs Tangem feed | the Atom feed emits frequent metadata-only "Certificate changed" entries (keyword counts, hashes, scheme data) that are not substantive cert events | compare the newest entry's substance (revocation / expiry / PP / EAL), not its presence; record non-events in state only
