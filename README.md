# BTC Jenga Map — Library

Machine memory and full history for the Bitcoin attack-surface ("Jenga") map.
Scheduled Claude tasks write here each night. People read the map in the Claude
Project; this repo is the change-detector state and the accumulating findings log.

## Files
- `RUNBOOK.md` — how each scheduled task runs, which sources it owns, the safety and token rules.
- `state.tsv` — the last-seen signal (version, hash or date) per source. A run opens a source only when its signal changed.
- `findings/` — dated, append-only findings log, one file per month.
- `to-check.md` — open tip-off items that one run leaves for the next.

## Rules (summary; full text in RUNBOOK.md)
- Record only what happened, when, the source and the fix status. **Never how to carry out an attack.**
- No secrets, keys or tokens in this repo. No private or business information.
- Never bypass robots.txt or CAPTCHAs; use feeds, git and official pages.
