# RUNBOOK — BTC Jenga Map scheduled tasks

## What this is
This repo is the machine memory for the Bitcoin attack-surface ("Jenga") map.
Scheduled Claude tasks read and write it each night. People read the map in the
Claude Project (the live doc). Division of work:
- **This repo** = the change-detector state and the full, dated findings log.
- **The Project doc** = the human-facing map and its "what changed" view.

## The Project (authoritative source list)
Live doc (open with the Docs tools): https://claude.ai/artifact/MFm5ckxRyjTc3WybnD3HPD
Tabs: "Block texts for the Jenga tower", "Source map", "Wallet map".
**The "Source map" tab is the master list of sources.** Always read it for the
current sources; this RUNBOOK only assigns them to tasks by section.

## The five tasks
| Task | When (Europe/Chisinau) | Covers |
|---|---|---|
| A Night sweep | every night 01:53 | Source map "Wide net" + "Mining, wallets and markets"; maker security pages; NVD/OSV; exploit trackers; on-chain and market monitors |
| E Morning catch-up | every day 06:37 | only the fastest theft/exploit feeds (short) |
| B Protocol and rules | Mon, Wed, Fri 00:41 | Source map "Bitcoin code and network" + "People, law and state" + "Cyprus" |
| C Audits and code watch | Sunday 00:13 | audits, incident lists, firmware release notes, the Wallet-map code files, research |
| D Certificates and roll-up | day 1 of month 00:27 | chip certificates, NIST PQC, slow standards; monthly log roll-up; fold new LESSONS.md lines into this RUNBOOK |

## How every run works
The repo is saved **before** the Project doc. If the doc step ever stalls, the
night's work is already safe in the repo.
1. Read `state.tsv` and `to-check.md` (small; read in full).
2. Open the Project "Source map" tab; take the sources for your task's sections.
3. For each source, get the **cheap signal** first: an RSS/Atom item, a git commit, a JSON/CSV field, or a GitHub release tag. For a page with no feed, fetch it and hash the part that matters.
4. Compare the signal to `state.tsv`. **Open the full source only when it changed.**
5. For each real change, append one line to `findings/<YYYY-MM>.md`:
   `YYYY-MM-DD | severity | block | source | what changed | fix status`
6. Leave or clear tip-offs in `to-check.md`.
7. If this run learned something about the **method** (a flaky source, a better signal, a false-positive pattern, a tip-off that paid off), append one line to `LESSONS.md`. See `LESSONS.md` for the format.
8. Update `state.tsv` for every source you checked (new signal + today's date).
9. **Commit all repo changes in one commit:** `TASK-<A..E> <YYYY-MM-DD> <n> findings`. The repo (findings, lessons, state, tip-offs) is now saved.
10. **Last, update the Project doc:** the affected block's note and the "Change log"; keep the map's "what changed" current. If this step stalls, the repo already holds the night's work.

## Severity (same as the map)
- **Red:** a maker or known researcher confirms weak key creation or key loss in a mapped wallet or a library it uses; an active theft or exploit; weak signature randomness.
- **Yellow:** a new physical attack on a mapped chip; a source removed; a draft rule that would bind.
- **Green/none:** no change, or routine.

## Tip-offs (one source points to another)
- A hack in the news (A) -> the same run checks that maker's page, NVD, and the wallet's code file.
- A Milk Sad or Ill Bloom update (A) -> re-read the wallet seed code files.
- A new chip certificate or a Donjon post (D) -> write a to-check for A to check the wallets using that chip.
- An LND or Core Lightning advisory (C) -> write a to-check about Zeus.
Write tip-offs as `- [ ] <task> <what to check>` in `to-check.md`; clear them when done.

## Token rules
- Read in full only `state.tsv` and `to-check.md`. Everything else by feed, git diff, or search.
- Keep each finding to one or two lines.
- Task D rolls the previous month's findings into a 5-line summary at the top of that month's file; keep full detail only for the current and previous month.
- Task D also folds new `LESSONS.md` lines into this RUNBOOK, then trims `LESSONS.md` to the last two months.

## Safety (always)
- Record what happened, when, the source, the fix status. **Never how to carry out an attack.**
- Never bypass robots.txt or CAPTCHAs. Use feeds, git, official pages.
- No secrets, keys or tokens in this repo. No private or business information.
- Do not change the sharing of the map, the Threats tab, or any artifact.

## Not searched (and why)
- Live status pages (status.*, the `.observer` status, githubstatus, dns.google, i2p, Tor status, Fedwire): show the current moment, not events; checked on demand during a suspected outage.
- Single BIP pages / en.bitcoin.it: the change is caught in the `bitcoin/bips` repo (task B).
- Backups: fallback links, opened only when a primary source is dead.
- CryptoQuant paid data: needs a paid plan; only the free research is read.

## If the GitHub tools are missing in a run
Stop and report in the Project. Do not try to bypass access.
