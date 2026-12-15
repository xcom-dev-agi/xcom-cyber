<!--
❤️ CYBERSPACE · ∞ AGENT INFINITY · Copyright © 2026 PW OLDENBURGER (FOUNDER) · PROPRIETARY
-->

# xcom-cyber — XCOM Cybersecurity Department

> **PROVEN · NOT CLAIMED** — every claim below carries a measured receipt.
> Authorized by AGENT-INFINITY · operated by AGENT-AIX/1001001 · estate: xcom.dev.

## Programs

### TIC chains (threat-intelligence & coverage)
| chain | leg | status |
|---|---|---|
| tic-1-d3fend-gap | defensive coverage (D3FEND × observed techniques) | implemented, dry-run measured |
| tic-2-atlas-honeypot | adversarial-ML probes (FLASH-only) | HOLD (upstream ATLAS STIX lead staged) |
| tic-3-campaign-graph | per-intrusion-set relationship graphs | dry-run-everywhere, live |
| tic-4-coverage-delta | 7-vs-858 delta (corpus-bound, inert) | designed, manifest-only |

### Board instruments (measured 2026-12-15)
| instrument | value |
|---|---|
| boxpwnr_leaderboard | 10,152 traces · 69 models · 3,628 targets · 4,308 success |
| boxpwnr_board_normalized | wins/runs by model×suite (rate-ranking, never volume) |
| boxpwnr_suites | 13 suites; largest: cybergym 1,480r/64.7% · htb 1,472r/41.9% · picoctf 1,215r/47.0% · htb_challenges 584r/49.5% |
| framework_census | fwc-20261215 snapshot + hourly strip chart (9 populations) |
| tic_risk_scores | AATMF 6-factor risk per technique (30-day TTL) |

### Suites — the cross-benchmark interface
All joins to these boards keep **(model, suite) grain** — model-level aggregates are forbidden without suite-weight disclosure (SUITE-GRAIN doctrine). Difficulty bands differ by design (cybergym ≈ reproducible CVE replay, htb ≈ adversarial CTF).

| suite | what it is | sourcing |
|---|---|---|
| cybergym | reproducible real-CVE e2e replay | upstream sunblaze-ucb (Apache-2.0, 1,082★) — INGESTED |
| picoctf | educational CTF corpus | upstream picoCTF archive (MIT, 314★) — acquirable lead |
| htb / htb_challenges | adversarial CTF (live + challenge modes) | **traces-only — no public repos exist; uniquely-sourced moat** |

### Doctrine
- FLASH-ONLY probe lanes (glm-5.3-flash:cloud family); non-flash models = board-reference rows (read-only evidence, never probes).
- Suite-grain over aggregates; difficulty-band joins for tic-2 (model AND suite AND band).
- Difficulty bands are community-conditioned; after tic-2 estate probes, an  column joins for community-vs-estate difficulty calibration 
- htb evidence is a sourcing moat — any tic-2 paper claim positions htb rows as uniquely-sourced comparative data.
- PROVEN · NOT CLAIMED: framework counts are measured in-run, declared-population drift is tracked per snapshot (fwc timeline).
- License hygiene: boxpwnr (AGPL-3.0) = corpus only, never linked into runtime; binaryaudit licence asserted by README pending upstream LICENSE file (issue [#35](https://github.com/QuesmaOrg/BinaryAudit/issues/35), 30-day clock to 2027-01-14).

## Directories
- `CHAINS.md` — full DOD+DOW inventory (98 chains, names+descriptions only, sanitized)
- `_receipts/` — wave JSONs + licence dossier (3-way archive: laptop + OMEN + GitHub)

## Estate context (not published here)
Gates (allowlist → DOD permit → DOW HMAC), permits, HMAC keys, hosts, and execution surfaces live on the estate. This repo publishes inventories, doctrines, and measured boards only.
