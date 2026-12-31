# RUNBOOK — BTC Jenga Map scheduled tasks

## What this is
This repo is the machine memory for the Bitcoin attack-surface ("Jenga") map.
Scheduled Claude tasks read and write it each night. People read the map in the
Claude Project (the live doc) and on the Threats page (the Jenga tower).
Division of work:
- **This repo** = the change-detector state and the full, dated findings log.
- **The Threats page** = the live Jenga tower (colours + "What changed lately" timeline).
- **The Project doc** = the human-facing write-up and its "what changed" view.

## The two live surfaces
- Project doc (Docs tools): https://claude.ai/artifact/MFm5ckxRyjTc3WybnD3HPD
  Tabs: "Block texts for the Jenga tower", "Source map", "Wallet map".
  **The "Source map" tab is the master list of sources.** Always read it for the
  current sources; this RUNBOOK only assigns them to tasks by section.
- Threats page (artifact **60a84e57-bbe3-4a62-9998-75492fd6b073**): the Jenga tower.
  Its live data is in that artifact's database, collection **threats**, one
  document per attack id. See "Feeding the live tower" below.

## The five tasks
| Task | When (Europe/Chisinau) | Covers |
|---|---|---|
| A Night sweep | every night 01:53 | Source map "Wide net" + "Mining, wallets and markets"; maker security pages; NVD/OSV; exploit trackers; on-chain and market monitors |
| E Morning catch-up | every day 06:37 | only the fastest theft/exploit feeds (short) |
| B Protocol and rules | Mon, Wed, Fri 00:41 | Source map "Bitcoin code and network" + "People, law and state" + "Cyprus" |
| C Audits and code watch | Sunday 00:13 | audits, incident lists, firmware release notes, the Wallet-map code files, research |
| D Certificates and roll-up | day 1 of month 00:27 | chip certificates, NIST PQC, slow standards; monthly log roll-up; fold new LESSONS.md lines into this RUNBOOK |

## How every run works
The repo is saved **before** the page db and the Project doc. If a later step
stalls, the night's work is already safe in the repo.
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
10. **Update the Threats page db** for each attack in your remit that changed (see "Feeding the live tower").
11. **Last, update the Project doc:** the affected block's note and the "Change log"; keep the map's "what changed" current. If this step stalls, the repo already holds the night's work.

## Feeding the live tower (the Threats page)
The Jenga tower is the artifact **60a84e57-bbe3-4a62-9998-75492fd6b073**. It reads
its live data from that artifact's database, collection **threats**, one document
per attack id. Update the attacks in your remit so the tower colours and the
"What changed lately" timeline stay current.

Tools: load `mcp__claude-artifacts__db_get` and `mcp__claude-artifacts__db_write`
with ToolSearch if they are deferred.

Document id = the attack id. Shape:
`{ "score": { "severity": 1-5, "likelihood": 1-5, "reason": "<one line>", "updated": "YYYY-MM-DD" }, "signals": [ { "date": "YYYY-MM-DD", "title": "<short what changed>", "source": "<name>", "url": "https://..." } ] }`

Per changed attack:
1. `db_get` collection "threats", id `<attack id>`, slug 60a84e57-bbe3-4a62-9998-75492fd6b073. If it does not exist, start from `{ "signals": [] }`.
2. Append the new signal to `signals` (dedupe by date+title). Keep at most the 12 newest.
3. Set `score` from the evidence: severity 1-5, likelihood 1-5, a one-line `reason`, `updated` = today.
4. `db_write` op "set" with ifVersion (omit ifVersion only if the doc did not exist). One write at a time; wait 2 s between writes.

Update only an attack that really changed this run. Do not rewrite a doc that has no new signal.

Attack map (id — home block — what to watch — owner):
- quantum-key-recovery — 1.1 — PQC breakage estimates (Google Quantum AI, NIST) — D
- pq-migration-delay — 1.3 — BIP-360 / bips repo / activation talk — D
- contested-soft-fork — 2.3 — chain splits, activation disputes (Optech) — B
- node-crash-bug — 5.1 — Bitcoin Core security advisories, CVEs — B (firmware/code deep check: C)
- eclipse-attack — 6.1 — eclipse / Sybil research and cases — B
- transaction-pinning — 7.2 — mempool / replacement, Core release notes — B
- developer-prosecution — 15.3 — privacy-tool prosecutions (DOJ, courts) — B
- mining-ban — 15.1 — state mining bans, capital controls — B
- weak-seed-randomness — 9.1 — maker firmware, seed thefts, Milk Sad / Ill Bloom — A (firmware deep check: C; breaking: E)
- reseller-tampering — 4.3 — maker reseller / supply advisories — A (deep: C)
- signing-interface-compromise — 11.1 — exchange / custody signing hacks, Safe — A (breaking: E)
- customer-data-leak — 13.2 — KYC / shipping-data breaches — A (breaking: E)
- peg-bug-drain — 10.2 — Liquid / Elements, sidechain pegs — A (deep: C)
- pool-concentration — 8.1 — pool hashrate share (mempool.space) — A
- liquidation-cascade — 12.2 — leverage / liquidations (CoinGlass) — A
- address-poisoning — 14.2 — address-poisoning scam reports — A
- wrench-attack — 14.1 — physical-coercion attacks (CertiK) — A

C and E append signals to the attacks marked for them; they do not own the others.
A brand-new kind of attack that is not in this list is **not** added by a task: the
tower shows only attacks defined in threats.json. Write a to-check line for a human
to add it, and record the finding in the repo and the Doc as usual.

## Severity (same as the map)
- **Red:** a maker or known researcher confirms weak key creation or key loss in a mapped wallet or a library it uses; an active theft or exploit; weak signature randomness.
- **Yellow:** a new physical attack on a mapped chip; a source removed; a draft rule that would bind.
- **Green/none:** no change, or routine.
The tower uses severity 1-5 × likelihood 1-5 (risk 1-25): 1-5 green, 6-11 yellow, 12-19 red, 20-25 flashing red.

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
- No secrets, keys or tokens in this repo or in the page db. No private or business information.
- Do not change the sharing of the map, the Threats page, or any artifact.

## Operating notes (folded from LESSONS, to 2027-01)
- Theft/exchange news: Cointelegraph RSS is the fast same-day signal for exchange/custody hacks (signing-interface-compromise); E reads it for exchange hacks, not wallet/protocol items only. It caught the Brasil Bitcoin hack the night sweep's framing passed over.
- ZachXBT public channel (t.me/s/investigations) serves a stale cached copy via WebFetch; rely on The Block / Cointelegraph for same-day theft news and treat the channel as a backup only.
- WebFetch serves stored copies about one day old for same-day RSS/JSON; the 01:53 A run sees only up to the prior day, so the 06:37 E catch-up covers that day's breaking items.
- sec-certs Atom feeds (e.g. the Tangem chip cert) emit frequent metadata-only "Certificate changed" entries (keyword counts, hashes, scheme data); treat only substantive events (revocation, expiry, protection-profile or EAL change) as findings, and record the rest in state.tsv.

## Not searched (and why)
- Live status pages (status.*, the `.observer` status, githubstatus, dns.google, i2p, Tor status, Fedwire): show the current moment, not events; checked on demand during a suspected outage.
- Single BIP pages / en.bitcoin.it: the change is caught in the `bitcoin/bips` repo (task B).
- Backups: fallback links, opened only when a primary source is dead.
- CryptoQuant paid data: needs a paid plan; only the free research is read.

## If the GitHub tools are missing in a run
Stop and report in the Project. Do not try to bypass access.
