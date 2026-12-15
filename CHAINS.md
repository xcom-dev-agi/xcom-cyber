<!--
❤️ CYBERSPACE · ∞ AGENT INFINITY · Copyright © 2026 PW OLDENBURGER (FOUNDER) · PROPRIETARY
-->

# CHAINS — DOD + DOW inventory (names & descriptions only)

> Live source: estate chain-index (generated 2026-12-15). Counts: {"total": 98, "orchestrator": 22, "service": 17, "maintenance": 13, "tool": 46}
> Purpose-only listing. No code, arguments, commands or internal paths.
> All operational chains run under the estate triple-gate
> (allowlist → DOD permit → DOW HMAC arming) — never agent-self-granted.

## DOW (`war/`) plane

| Chain | Description |
|---|---|
| 10011001.sh | AGENT 10011001 — "HARD NUMBERS" for radar.xcom.dev check → plan → apply → verify, like recon-agent.sh: R1 check: CH reachable, data fresh, snapshot current R2 p |
| aix-ble-autonomous-chain.sh | inventory entry |
| aix-hackrf-autonomous-chain.sh | inventory entry |
| aix-m1-deep-recon.sh | inventory entry |
| aix-rtl433-decode-watch.sh | aix-rtl433-decode-watch.sh — NIGHTLY LIVE rtl_433 decode leg (directive 2026-11-03, controller rec #2, AGENT-AIX). WHY: passive burst history. The sensor speaks |
| attack-chain-aix.sh | attack-chain-aix.sh — NEW full-recon chain, AGENT-AIX commission (2026-11-14) |
| attack-chain-v2.sh | XCOM ATTACK-CHAIN v2 — recon → web recon → nuclei → report Phases: P0 allowlist check + evidence dir P1 nmap aggressive (-sV -sC -A --top-ports 1000; fallback - |
| attack-chain-v3.sh | XCOM ATTACK-CHAIN v3 — fullport nmap → parse → nuclei deep → sqlmap → glm advisory → MITRE map → report (v3.0.5 semantics) Phases: P0 allowlist + evidence dir P |
| attack-chain-v4-extended.sh | XCOM ATTACK-CHAIN v4-EXTENDED — thin wrapper: attacks-chain-v4 with --mode deep Emits its own K16 run-row chain 'attack-chain-v4-extended'. Usage: [redacted]att |
| attack-chain-v4.sh | XCOM ATTACK-CHAIN v4 — service-branch router (v4 rebuild) Consumes a MANDATORY --nmap-xml (produced by v1–v3/extended-recon), parses it, builds a routing table  |
| attack-chain-v5-extended.sh | XCOM ATTACK-CHAIN v5-EXTENDED — thin wrapper: attack-chain-v5 with --mode deep Emits its own K16 run-row via chain-id override. Usage: [redacted]attack-chain-v5 |
| attack-chain-v5.sh | XCOM ATTACK-CHAIN v5 — the PRIMARY chain (v5.1 semantics) Positional TARGET (v5/war style). Phases: P0 allowlist + evidence dir P1 nmap (-sV -sC -p- --min-rate  |
| attack-chain-v6-burst.sh | attack-chain-v6-burst.sh — FAST REPEATED bursts, MITRE-driven (NEW chain) WHY (controller directive 2026-10-20: "you have to repeat the attacks fast, nuclei wil |
| chain-closeout-watch.sh | chain-closeout-watch.sh — GENERIC chain closeout receipt (2026-11-11, controller commission) Contract: NO chain launch may ever outrun its Telegram notification |
| chain-fire.sh | chain-fire.sh — UNIVERSAL chain launcher with TG lifecycle contract (2026-11-11, controller commission: "TG lifecycle legs on ALL chains") SOLVES the coverage g |
| chain-tg.sh | chain-tg.sh — TG lifecycle library (sourced by chains; 2026-11-11 universal contract v2) Usage in any chain body: source chain-tg.sh; chain_tg_init Optional mid |
| dow-ac-7aix-ch.sh | dow-ac-7aix-ch.sh — NATIVE-CH successor of dow-ac-7aix.sh (NEW 2026-11-11, controller directive: a native-CH successor would complete the D1-retirement sweep of |
| dow-ac-7aix.sh | XCOM DOW AC-7AIX — 7-chain batch orchestrator Fresh shared recon pass (one nmap.xml), then fires NOHUP-backgrounded: v1, v2, v3, v4, v5, war1 (war-chain.sh), wa |
| erw3-mitre-enrich.sh | erw3-mitre-enrich.sh — (2026-11-11, controller commission) feed erw3's mitre_full.txt (full-framework corpus artifact) to the CVE↔ATT&CK correlator path: for ev |
| extended-recon-chain.sh | XCOM EXTENDED-RECON-CHAIN — P0→P5 extended recon (rebuild) P0 prep: allowlist + evidence dir ext_<target>_<ts> P1 ext-nmap: nmap -sS -sV -p- --min-rate 3000 -oX |
| extended-recon-war-v3.sh | extended-recon-war-v3.sh — EXTENDED-RECON → WAR chain (NEW 2026-11-11, controller commission) NEW chain (chain-integrity EDIT rule: this is a NEW file, no exist |
| hp-digest-aggregate.sh | hp-digest-aggregate.sh — ONE hourly aggregate honeypot digest → Telegram. 2026-11-11: replaces the six per-lane runtime digests (each lane sets DIGEST_QUIET=1 a |
| hp-hit-alert.sh | hp-hit-alert.sh — XCOM per-hit honeypot notifier ([redacted] --user service) Streams NEW honeypot hits from ClickHouse honeypot.hp_events and sends a DETAILED T |
| hp-hit-all-alert.sh | hp-hit-all-alert.sh — (2026-11-11, controller commission) ALL-hits alert for the admin.xcom.dev honey-trap surface. v2 2026-11-11 (controller: "secrets on m1 .. |
| hp-hit-digest.sh | hp-hit-digest.sh — AGGREGATED honeypot notification (one Telegram message per window) WHY THIS EXISTS (2026-10-20, controller report: "every minute a noti is se |
| hp-hit-external-alert.sh | hp-hit-external-alert.sh — (2026-11-11) filtered resurrection of hp-hit-alert: alerts ONLY on EXTERNAL hits (data_class = 'real'), self-traffic excluded. Usage: |
| hp-hourly-digest.sh | HOURLY HONEYPOT DIGEST → Telegram (both bots: primary + rate-limit backup) Fixed 2026-09-30: correct most-recent-hour windows (SQLite 'now' based), IP filter vi |
| hp-real-drop-canary.sh | hp-real-drop-canary.sh — (2026-11-11, controller rec #4) REAL-ATTACK-DRY canary zero-'real' is VALID at night / quiet hours. Page ONLY when: * capture plane is  |
| radar-enrich.sh | RADAR ENRICHMENT — XCOM first-party country distribution × Cloudflare Radar global shares → xcom_training.radar_enriched (with SELF-ATTACK labeling: NL majority |
| radar-history.sh | RADAR HISTORY — fetch N days (default 7) of Cloudflare Radar L7 top origin+target countries per day → radar_global (ts = day 12:00 UTC). Uses CH over Tailscale  |
| radar-ingest.sh | XCOM RADAR INGEST — Cloudflare Radar → ClickHouse xcom_training.radar_global Hourly: L3 attack timeseries, L3/L7 country summaries, L7 http_method. Auth: CLOUDF |
| radar-snapshot-ch.sh | Publish radar_snapshot to radar.xcom.dev worker KV (hourly, after enrich) |
| radar-snapshot.sh | Publish radar_snapshot to radar.xcom.dev worker KV (hourly, after enrich) |
| recon-agent.sh | XCOM RECON-AGENT (rebuild) — R1→R6 recon plan + fresh data + K16 record R1 target plan: light nmap (-sV -sC -p- --min-rate 1500 --open) → recon-plan.json R2 nma |
| recon-lib.sh | recon-lib.sh — SHARED persistence helper for reconstructed attacker commands Extracted 2026-11-11 from hp-hit-alert.sh (SOT lane) so every recon-capable lane pe |
| rf3-decoy-war-chain.sh | inventory entry |
| terminal-monitor.sh | terminal-monitor.sh — XCOM terminal/chain monitor ([redacted] --user service) Monitors: chain launcher liveness, war/x7 logs tail, DOD state; notifies via tg-se |
| tg-command-gateway.sh | tg-command-gateway.sh — XCOM Telegram command gateway (inbound) Long-polls getUpdates (@xcom_dev_bot); ONLY messages from TELEGRAM_CHAT_ID accepted. Commands: / |
| tg-send.sh | tg-send.sh — shared Telegram sender with rate-limit (429) fallback usage: tg-send.sh "message text" Primary bot: @xcom_dev_bot → on 429/retry_after falls back t |
| v5-v6-cve-enrich.sh | v5-v6-cve-enrich.sh — WRAPPER (2026-11-01, controller rec): resume the 309h-stalled v5/v5e chains WITH CVE↔ATT&CK correlation. Chain-integrity doctrine: the fro |
| war-chain-corpus-emulation.sh | war-chain-corpus-emulation.sh — replay the SHAPES of real attacks, then prove the capture plane recorded them. Closed-loop detection parity. WHY (2026-10-19, co |
| war-chain-v3.sh | XCOM WAR-ROUTER v3.2.2 (war-chain-v3) W0 read latest chain_retro/K16 history (ClickHouse SELECT, stdin, best-effort) W1 own quick recon (nmap top-1000) → --nmap |
| war-chain.sh | war-chain v1 — master router chain (2026-09-18) Conductor that wires ALL other chains: - recon FIRST (K1-equivalent: nmap + httpx fingerprint) - then DECIDES wh |
| war-infinity.sh | WAR-INFINITY — run war-chain-v3 forever: verbose, bug recording, data-transfer checks Each cycle: 1. Fresh war-chain-v3 run against target (default admin.xcom.d |
| xcom-hourly-report.sh | XCOM hourly agent+heartbeat report → Telegram (1x/uur) + changelog (elke run) Stop: touch /tmp/xcom-report.stop |
| xcom7-infinity-ch.sh | xcom7-infinity-ch.sh — NATIVE-CH compliant successor of xcom7-infinity.sh (NEW 2026-10-31, D1-LOCAL-ONLY rewiring — the frozen original is untouched) WHY THIS E |
| xcom7-infinity.sh | XCOM-7-INFINITY — ALL 7 attack chains (v1,v2,v3,v4,v5,v4e,v5e) IN PARALLEL, forever. Per cycle: - Fire all 7 chains SIMULTANEOUSLY (nohup, [redacted]-x verbose  |
| xcom8-infinity-ch.sh | xcom8-infinity-ch.sh — successor of xcom7-infinity-ch.sh (2026-11-11, controller directive: "xcom8 copy + implement [redacted] launches (nmap etc), and add suri |
| capture_incident_evidence.sh | FORENSIC EVIDENCE CAPTURE -- ClickHouse landing-tier loss, 2026-09-17 Read-only. Writes a single record file. Does NOT modify the datastore. |
| ch_data_check.sh | Authoritative data-presence check. Runs entirely on OMEN so the argv-splitting ssh wrapper cannot corrupt the SQL. |
| ch_diag_metadata.sh | Diagnose + locate ClickHouse metadata after the system-log table reset. |
| ch_incident_scope.sh | INCIDENT SCOPE ASSESSMENT: what did the ClickHouse landing tier lose? |
| ch_syslog_health.sh | Diagnose ClickHouse system log table health: which tables are readable, and what the catalog thinks their UUID / store location is. |
| ch_ttl_probe.sh | Decide whether the config.d <ttl> elements are honoured when ClickHouse creates the system log tables. Runs in a throwaway container with a tmpfs data dir, so t |
| cleanup_orphan_store_dirs.sh | Reclaim ClickHouse store dirs that no table part references any more. Context: after the TTL config was added, ClickHouse renamed each un-TTL'd system log table |
| load-ble-observations.sh | load-ble-observations.sh — BLE observation plane loader (directive 2026-11-01). Maps the historical raw packet-sniff corpus (xcom_rf.ble_observations, 66 739 ro |
| load_kali_corpus.sh | Load the regenerated Kali corpus NDJSON into xcom_training.<table>s. SQL + data both ride on STDIN. Uses a bumped VERSION so ReplacingMergeTree(version) superse |
| rebuild_xcom_training.sh | Rebuild xcom_training from the repo's DDL files (schema + curated rows). Every statement goes over STDIN -- never --query. |
| reset_syslog_tables.sh | DISABLED - DO NOT RUN. This script destroyed the honeypot landing tier on 2026-09-17. It is kept only as an incident record. See: war/chains/records/ROOTCAUSE-2 |
| rootcause_evidence.sh | ROOT CAUSE: find the DROP statements in the persistent server log file (/var/log/clickhouse-server/*.log survives restarts, unlike system.query_log) |
| verify_recovery.sh | Post-recovery parity verification. Read-only. Short, filtered output. |
## DOD (`dod/`) plane (permit-gated)

| Chain | Description |
|---|---|
| ai-manipulation.sh | ai-manipulation.sh — LLM/AI endpoint abuse + prompt-injection probing WHY (controller directive 2026-10-20: "ai manipulation") The corpus contains a distinct at |
| aix-campaign.sh | aix-campaign.sh — sustained multi-chain attack campaign against ONE authorized target WHY A single deep chain proves one path works. A CAMPAIGN proves coverage: |
| aix-maximum.sh | aix-maximum.sh — MAXIMUM PRESSURE orchestrator (until stopped) WHY (controller directive 2026-10-20: "repeat the attacks fast ... massive credential attacks or  |
| aix-model-mixer.sh | aix-model-mixer.sh — OMEN model rotation for command reconstruction (NEW 2026-10-31) Purpose: the §6 INFINITY-LOOP-DB lesson — reasoning-class models return EMP |
| aix-omnirecon.sh | aix-omnirecon.sh — OMNIRECON chain (NEW 2026-11-11, controller commission) v2 (2026-11-11): temporal comparison + capture-bound join + lane ladder. NEW-GEN reco |
| aix-practice-loop.sh | aix-practice-loop.sh — UNTIL-STOPPED practice loop: recon → attack → ingest → reconstruct WHY A campaign fires a fixed list and exits. Practice does not: it tre |
| aix-recon-quest-chain.sh | aix-recon-quest-chain.sh — NEW chain (2026-10-31, AGENT-AIX reconstruction quest) Source of truth for every hop: the reconstructed-command corpus built from M1  |
| aix-recon-quest.sh | aix-recon-quest.sh — INFINITY LOOP reconstruction quest orchestrator (NEW 2026-10-31) Controller authorization: AGENT-INFINITY 2026-10-31 ("open the DOW & DOD . |
| artex-http.sh | inventory entry |
| atlas-http.sh | inventory entry |
| cga-heartbeat.sh | inventory entry |
| corpus-swarm.sh | corpus-swarm.sh — CORPUS-DRIVEN swarm: up to 33 concurrent workers WHY (controller directive 2026-10-20: "corpus driven attack chains, you can make as much as 3 |
| corpus-trick-replay.sh | corpus-trick-replay.sh — replay EVERY trick the honeypot ever captured WHY (controller directive 2026-10-20: "read all tricks ... ingest data and the full honey |
| credential-storm.sh | credential-storm.sh — MASSIVE credential attack, corpus-derived targets WHY (controller directive 2026-10-20: "launch massive credential attacks") The honeypot  |
| dod-agent.sh | dod-agent.sh — XCOM Department of Defence agent analyse → plan → generate → verify (+ optional TG report via tg-send.sh) READ-ONLY on live firewalls; generated  |
| dod_common.sh | inventory entry |
| dow-ac-7aix.sh | XCOM DOW AC-7AIX — 7-chain batch orchestrator Fresh shared recon pass (one nmap.xml), then fires NOHUP-backgrounded: v1, v2, v3, v4, v5, war1 (war-chain.sh), wa |
| enigma-bridge.sh | inventory entry |
| extended-recon-chain-v2.sh | extended-recon-chain-v2.sh — extended recon P0→P6 + XCOM-OP capture canaries XCOM EXTENDED-RECON-CHAIN v2 — P0→P5 extended recon + XCOM-OP canaries v2 (2026-11- |
| extended-recon-chain.sh | XCOM EXTENDED-RECON-CHAIN — P0→P5 extended recon (rebuild) P0 prep: allowlist + evidence dir ext_<target>_<ts> P1 ext-nmap: nmap -sS -sV -p- --min-rate 3000 -oX |
| grafana-bridge.sh | inventory entry |
| honeypot-replay.sh | inventory entry |
| max-recon.sh | inventory entry |
| mitre-http.sh | inventory entry |
| ng0-analysis-bridge.sh | inventory entry |
| ng0-extreme-recon.sh | ng0-extreme-recon.sh — NG-0: EXTREME RECON ORCHESTRATOR. Orchestrates every recon chain in the indexed fleet against ONE authorized target, harvests ALL finding |
| ng1-cred-harvest-chain.sh | inventory entry |
| ng2-c2-exfil-chain.sh | inventory entry |
| ng3-webshell-persist-chain.sh | inventory entry |
| ng5-ble-rf-crossover-chain.sh | inventory entry |
| playwright-bridge.sh | inventory entry |
| recon-agent.sh | XCOM RECON-AGENT (rebuild) — R1→R6 recon plan + fresh data + K16 record R1 target plan: light nmap (-sV -sC -p- --min-rate 1500 --open) → recon-plan.json R2 nma |
| recon-corpus-driven.sh | recon-corpus-driven.sh — recon whose PLAN comes from our own attack corpus. WHY THIS IS DIFFERENT FROM recon-agent.sh recon-agent.sh runs a fixed nmap→paths→ban |
| rf3-device-recon-chain.sh | inventory entry |
| sqlite-bridge.sh | inventory entry |
| ts-state-snap-laptop.sh | inventory entry |
| wave-self-heal.sh | wave-self-heal.sh — OMEN-side knowledge-wave self-heal (2026-12-05, controller rec). Self-heal-with-receipt doctrine (sites/AGENTS.md, binding 2026-11-01): 1. d |

---
*Gates, targets, permits, HMAC keys, hosts and execution surfaces are not published.*
*This inventory evidences breadth; capability lives on the estate.*
