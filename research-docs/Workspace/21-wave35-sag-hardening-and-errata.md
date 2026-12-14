# 21 · Wave 3.5 SAG Hardening, Claim Quarantine & Research Documentation Errata

> **Document Type:** Non-Frozen Wave 3.5 Hardening & Research Corrections Record (`W35-10A`)  
> **Date:** `2026-12-14`  
> **Branch:** `docs/Thang-wave3-wave35-research-validation` (consolidated Wave 3 + Wave 3.5 PR from `Document@8edb5ae`)  
> **Baseline Commits:** `sag-laya-integration@103df40` · `DATN_BE@c6ccc57` · `DATN_FE@1b4b5a1` · `Dataset@0f27f95` · `Document@8edb5ae`  
> **Frozen Spec Compliance:** Strictly obeys [`Document/.agents/rules/strict-core-specs-freeze.md`](../../.agents/rules/strict-core-specs-freeze.md) §2 — **ZERO files under `architecture/`, `database-design/`, or `deploy/` were modified.** All required frozen-spec amendments are staged for Thang's explicit approval in `WAVE35_SAG_HARDENING/research_corrections/frozen_spec_errata_proposal.md`.

---

## 1. Context & Continuity from Wave 3 Validation

Wave 3 (`WAVE3_AI_RESEARCH_VALIDATION/FINAL_ACCEPTANCE_REPORT.md`, `26_RESEARCH_CLAIM_LEDGER.csv`, `29_REQUIRED_RESEARCH_CORRECTIONS.md`) completed a 100% live, zero-leakage scientific audit of Continuum AI (`$0.936050` verified live spend, `83/83` regression tests passing, `80/80` historical claims audited). Wave 3.5 executes two coordinated workstreams:
1. **Production Engineering Hardening (`W35-01`..`W35-08`):** Closing the exact storage, security, retrieval, conflict-resolution, citation-critic, and streaming bottlenecks uncovered empirically in Wave 3 (`C0 -> C1 -> C2 -> C3`).
2. **Immediate Research Claim Quarantine & Publication Correction (`W35-10A`) + Controlled Regression Validation (`W35-09`):** Emitting clean versioned publication successors (`poster_A0_v6_wave3.html/.pdf`, `abstract_v2_wave3.tex`), deprecating tainted historical benchmark logs (`BENCHMARK_RUNS.md`), applying non-frozen SRS errata (`Report 3`), and enforcing an automated claim-consistency linter (`verify_submission_claims.py`).

---

## 2. Revalidated `C0` Baseline & Canonical Denominators (`sag@103df40`)

All headline metrics published in Wave 3.5 assets derive directly from immutable Wave 3 raw outputs (`EXP-RET-FULL-LIVE-20261213`, `EXP-SEC-PHASE-E-LIVE-20261213`, `EXP-E2E-STAGE4C-LIVE-20261213`) with exact denominator disambiguation:

| Axis | Verified `C0` (`B6/A00`) Value | Exact Denominator & Provenance Disclosure |
| :--- | :--- | :--- |
| **Clean Testbed Inventory** | `885` doc versions (`473` eligible, `412` ineligible incl. `311` Tier-4 Task Notes; `9` `@v1->@v2` chains); `370` on-disk cases (`306` IR-answerable + `20` unanswerable/empty-gold + `44` ACL DENY) | `0` corpus gold-leakage hits (`master_aggregate_sha256 = 093e1c1d...`). Enterprise-4 (`358` pool: `271 dev / 87 test`) is `100% synthetic` & `0% human-reviewed`. |
| **Primary Retrieval (`n=306` ITT)** | `Hit@5 = 87.25%`, `Recall@5 = 81.27%` (`Macro-7 = 82.82%`), `Recall@10 = 86.31%` (`#1` among `B0..B6`), `MRR@5 = 0.7824`, `nDCG@5 = 0.7618`, `EvCov@5 = 65.08%`, `EvCov@10 = 68.45%` | `B6 >> B0` (`+20.16 pp` R@5, `p_HB < 1e-4`); `B6 >> B1` (`+5.76 pp` R@5, `p_HB_fam = 0.0018*`, `r_rb = +0.627`); `B6 > B2` (`+3.95 pp` MRR@5, `p_HB_fam = 0.0093*`; `+23.43 pp` EvCov@5); `B6 > B3` (`+3.86 pp` R@10, `p_HB_fam = 0.0003*`). |
| **Stratified & Policy D Retrieval** | Public-3 (`n=115`): **`99.02%` R@5 / `99.13%` MRR@5** (`VN-MTEB 99.00%`); Enterprise-4 (`n=191`): `70.58%` R@5; Policy D (`n=278`, `knowledge_eligible=True`): **`84.06%` R@5 (`#1` among `B0..B6`)**; Multi-Hop (`n=89` ITT = `88` corpus-backed + `1` task-only): `MH_all@5 = 57.30%`, `MH_all@10 = 67.42%` | `A07b` (`-soft_bipartite`) reaches `81.84%` R@5, `86.59%` R@10, `84.57%` Policy D, `59.55%` `MH_all@5` (`W35-04` tuning basis). |
| **Security & ACL (`82` Live Probes)** | **`100.0%` ABR (`44/44` Core-7 + `11/11` synthetic `SEC-ACL`)**, `0.0%` leakage across `B1..B5`, `0.0%` FDR, `29.18 ms` revoke, causal `A08` Pre-ANN proof | Application-level SQL scope resolution + Pre-ANN Qdrant payload filter. Exposes **`GAP-SEC-01`** (BE SSE recheck), **`GAP-SEC-02`** (`VER-GOV-05` in-flight stream TOCTOU canary leak), and **`GAP-SEC-07`** (`ATK-SEC-08` Tier-4 `knowledge_eligible=False` leak) -> fixed in Sprint 1 (`W35-01`, `W35-02`). |
| **Stage 4C E2E Quality (`n=465`)** | `100.00%` structural citation validity (`0/664` broken, unauthorized, or `valid_to`-superseded). Search `B6` (`n=120`, `J2 n=92`): `J2 = 3.261`, `J1 Faith = 4.433` (`85.85%` claims, `0.63%` contra), `CitP = 56.12%` strict / `82.66%` given-cited, `FRR = 32.46%`, `MNC = 4/120 (3.33%)`. `Agent_Full` (`n=30`, `J2 n=25`): `J2 = 3.720`, `FRR = 4.0%` (`9×` lower), `0.00%` contra, `CitR +22.73 pp*`, `MNC = 5/30 (16.67%)` | `100%` (`7/7`) unique MNC cases are `knowledge_eligible=False` (`W35-01`). Blinded `DeepSeek-V3.2` judge (`93.33%` J3 swap consistency, `0%` bias) is an automated proxy (`HUMAN_REVIEW_NOT_EXECUTED`). |
| **Latency & Ingest Cost** | Retrieval: Cold `869.1 ms` (`p95 = 1,675.2 ms`, `<2s` MET), Warm `255.1–324.0 ms`. Search `B6` buffered `TTFVAD p50 = 5,601.2 ms` on **matched `n=77` (`<= E2E p50 = 5,602.0 ms`)** vs **all-`120` `E2E p50 = 5,262.4 ms` (`p95 = 11,359.8 ms`)**. `Agent_Full`: `TTFVAD p50 = 17,264.3 ms <= E2E p50 = 17,267.8 ms` (`11,863.6 ms` without Claim Critic; `0/45` Fast-Pass hits). Ingest (`885` docs): `$0.046144` (`7,454.2s`, `65.3%` post-ready conflict LLM; core indexing `0` LLM tokens) | `0/465` latency-invariant violations (`0 <= retrieval <= TTFVAD <= E2E`). Streaming `< 2–3s` TTFT target NOT met under buffered emission -> targeted by `W35-06`, `W35-07`, `W35-08`. |

---

## 3. Wave 3.5 Research Claim Quarantine & Deliverable Inventory (`W35-10A`)

All `34` contradicted, `1` unsupported, and `8` unreproduced historical claims tracked in `WAVE3_AI_RESEARCH_VALIDATION/26_RESEARCH_CLAIM_LEDGER.csv` (`CLM-001..CLM-080`) have been quarantined or corrected without deleting any historical artifact:

1. **Versioned A0 Poster (`poster_A0_v6_wave3.html` & `poster_A0_v6_wave3.pdf`):** Clean Wave 3 validated replacement superseding `poster_A0_v5.pdf` (preserved untouched), with exact provenance stamp `[EXP-RET-FULL-LIVE-20261213 | sag@103df40 | n=306 / Policy D n=278 | 100% LIVE]`, transparent upstream `Zleap-AI/SAG` (`arXiv:2606.15971`) attribution, verified `01_ARCHITECTURE_TRUTH_MAP.md` execution order, honest `GAP-SEC-01/02/07` disclosure, and Wave 3.5 status.
2. **Versioned Conference Abstract (`abstract_v2_wave3.tex`):** Clean LaTeX successor superseding `abstract.tex` / `abstract.pdf` (preserved untouched), replacing leaked historical scores with live Wave 3 results and explicit epistemic hold gates.
3. **Dataset Deprecation Banner (`wave35-dataset/BENCHMARK_RUNS.md`):** Prepends an explicit Wave 3/3.5 deprecation notice marking pre-Wave-3 `Universe B` historical runs as invalidated by gold leakage (`53` hits) and cache replay (`301/326`), while keeping every historical line intact for auditability.
4. **Non-Frozen SRS Surgical Errata (`Technical-Writing-Document/Submit-Report/Continuum_AI_Report3_Software_Requirement_Specification.md`):**
   - Resolves Project Creator bootstrap contradiction (`L19`, `L277`, `L598`, `L615`) to `TEAM_LEADER` (matching `BR-07` at `L1395` and live `DATN_BE@c6ccc57`).
   - Marks legacy V1 Audio Interview (`WS /ws/handover` + Whisper) & Learning Path subsections (`L55`, `L151-152`, `L1118-1166`, `L1311`, `L1332`) as superseded by Wave 2 Handover V2.
   - Replaces legacy prototype vector-store naming at `L1302`, unimplemented `mTLS` at `L1313` (`X-SAG-BFF-Service-Token + signed JWT principal assertion`), clarifies matched `n=77` `TTFVAD` vs `n=120` all-attempts `E2E` at `L1361`, and specifies Application SQL + Pre-ANN Qdrant ACL with `GAP-SEC-01/02/07` disclosure at `L1372`.
5. **Frozen Spec Errata Proposal (`WAVE35_SAG_HARDENING/research_corrections/frozen_spec_errata_proposal.md`):** Formal `strict-core-specs-freeze.md` §2 Stop-and-Assess impact table covering `architecture/01_, 03_, 04_, 05_, 06_, 07_` and `database-design/06_, 11_` awaiting Thang's explicit approval.
6. **SAG README Audit Patch Note (`WAVE35_SAG_HARDENING/research_corrections/sag_readme_corrections.md`):** Exact line-by-line remediation for `sag-laya-integration/README.md`, `SAG/README.md`, and `SAG/.env.example` queued for Sprint 4 synchronization.
7. **Automated Claim-Consistency Linter (`WAVE35_SAG_HARDENING/research_corrections/verify_submission_claims.py`):** Verifies `0` unquarantined banned legacy claims across all publication and Wave 3.5 report assets (`EXIT CODE 0`).

---

## 4. Wave 3.5 Hardening Tracks & Verified Controlled Progression (`C0 -> C1 -> C2 -> C3`)

All three Wave 3.5 engineering checkpoints (`C1`, `C2`, `C3`) were executed **100% live** at **`$0.000000` paid spend** (`DEC-W35-001`) against the isolated clean Core-7 testbed (`sag_wave35_eval`, `885` doc versions = `473` eligible / `412` ineligible, Qdrant `search_units_b50000000000000000000001..07`, `10,167` points, exact `Qwen/Qwen3-Embedding-0.6B` `1024-d` parity, `0` corpus gold leakage, `0` cached replay):

| Checkpoint | Included Hardening Tasks | Policy D `R@5` (`n=278`) | Policy D `MRR@5` | Policy D `Hit@5` | Policy D `MH_all@5` (`n=74`) | Fixed `R@5` (`n=306`) | Top-5 `must_not_cite` (`n=60`) | Core-7 ACL (`n=44`) & `ATK-SEC-08` | Warm `p50 / p95` (ms) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **`C0`** | Wave 3 Baseline (`sag@103df40`, `DATN_BE@c6ccc57`, `DATN_FE@1b4b5a1`) | `0.8406` | `0.7984` | `0.8813` | `0.6622` | `0.8127` | `34/60 (56.7%)` | `44/44` OK · `ATK-SEC-08` FAIL (`GAP-SEC-01/02/07` OPEN) | `255–324` *(Cold `869/1675`)* |
| **`C1`** | Sprint 1: `W35-03` (`jobs.id` UUID fix, `max=32`), `W35-01` (5-layer `knowledge_eligible=True` Pre-ANN gate), `W35-02` (`GAP-SEC-01/02/07` closed) | **`0.8780`** (`+3.75pp*`, `p_holm=0.0287`) | **`0.8600`** (`+6.16pp*`, `p_holm=0.00016`) | **`0.9173`** (`p_holm=0.0425`) | `0.6757` | `0.8173` | **`0/60 (0.0%)`** | **`44/44` (`0%` `B1..B5`) · `ATK-SEC-08` PASS** | `353.8 / 1601.8` |
| **`C2`** | Sprint 2: `W35-04` (`MDP v2` `P4` locked `soft_bipartite=0.40, artifact_2hop=1.15, cap=0.76`), `W35-05` (canonical PG16 lock DAG, atomic KCR upsert, real-corpus `46.55%` pre-enqueue + `3.70%` Stage A pre-screen; `75%` on synthetic fixture) | **`0.8814`** (`+4.09pp*`, `p_holm=0.0103`) | **`0.8595`** (`+6.11pp*`, `p_holm=0.00010`) | **`0.9173`** (`p_holm=0.0259`) | **`0.7027`** (`+4.05pp`) | **`0.8193`** | **`0/60 (0.0%)`** | **`44/44` (`0%` `B1..B5`) · `ATK-SEC-08` PASS** | `296.1 / 1542.0` |
| **`C3`** | Sprint 3: `W35-06` (windowed Fast-Pass `14/77` `2.8×`, `0%` false fast-pass), `W35-07` (`API AbstF1 0.500->0.909`, `45/77` cit. repair), `W35-08` (`DEC-W35-004` verified streaming, BE/FE SSE) | **`0.8814`** (`Δ vs C2 = 0.0000`, `p_holm=0.0103` vs `C0`) | **`0.8595`** (`+6.11pp*`) | **`0.9173`** (`+3.60pp*`) | **`0.7027`** (`+4.05pp`) | **`0.8193`** | **`0/60 (0.0%)`** | **`44/44` (`0%` `B1..B5`) · `ATK-SEC-08` PASS** | **`249.7 / 1063.7`** |

*Key Causal Attribution & Cross-Repo Verification (`EXP-W35-C3-LIVE`, `EXP-W35-C0-MATCHED-LOCAL`, `10_W35_09_BENCHMARK_COMPARISON.md`, `FINAL_RELEASE_ACCEPTANCE_REPORT.md`):*
- **Matched Local Causal Attribution (`EXP-W35-C0-MATCHED-LOCAL`, `$0.000000` live):** Across `10,154/10,154` shared Qdrant corpus hashes (`a400` vs `b500`), vectors are bit-identical (`cos_min = 1.0000`). Re-running unmodified `C0` (`sag@103df40`) on the exact same local `:18089` Qwen3 server separates query-embedding precision variance (`+0.54 pp`, `p_holm = 1.0000`, NS) from pure Wave 3.5 source-code lift: **`C3 - C0_matched_local` achieves `+3.55 pp` Policy D `R@5` (`0.8460 -> 0.8814`, `p_holm = 0.0262*`) and `+5.96 pp` `MRR@5` (`0.7999 -> 0.8595`, `p_holm = 0.0002*`)**, driven primarily by `W35-01` eligibility filtering (`+3.21 pp R@5`, `+6.01 pp MRR@5`), with `W35-04` adding `+0.34 pp` `R@5` / `+2.70 pp` `MH_all@5` and **no observed degradation on the untouched internal Enterprise TEST split (`n=37` Policy D: `0.7162 -> 0.7973`, `+8.11 pp`, exact `C3=C2=C1` parity; Doc-Disjoint `n=13`: `R@5=0.9231`, `R@10=1.0000`; external out-of-domain generalization requires a separate independent holdout)**.
- **Real-Corpus `W35-05` Stage A Honesty (`885` docs, `$0.000000` live):** `W35-01` excludes `412/885 (46.55%)` versions pre-enqueue (`63.98%` on Ent-4), while Stage A removes `762/20,607 (3.70%)` post-Qdrant (`cos >= 0.72`) pairs (`1.31%` on Ent-4; `14.40%` `retrievalci_v0`, `10.79%` `org2_nova`, `8.74%` `org4_mediflow`, `0.43%` homogeneous `org1_northstar`) with `0/40` sampled semantic contradictions dropped; live monetary conflict savings and timeout rate remain `BLOCKED_BY_PAID_API_APPROVAL`.
- **Security, Concurrency & Final Release Gates:** `GAP-SEC-01`, `GAP-SEC-02` (live Redis 7.2 pub/sub `4.762 ms` after `revocation_guard.py` cold-import fix, cold `MGET` `4.254 ms`, PG16 PK `p50=9.751 ms`, Redis-down PG16 fallback, PG-down fail-closed, `0.0%` mid-stream canary leak), and `GAP-SEC-07` (`0` ineligible Top-5 hits, `0/60` MNC, live 7-state `ATK-SEC-08 PASS`) are verified closed across `wave35-sag` (`37/37` Ruff `0`, `308/308` pytest), `wave35-be` (clean `npm ci`, full lint/tsc/nest build, `2,107/2,107` Jest incl. MongoDB memory & mTLS `24/24`), and `wave35-fe` (clean `npm ci`, full lint/typecheck/Turbopack `91/91` build, `268/268` Vitest, `435/435` EN/VI), plus live isolated BE+FE+SAG API E2E (`10/10`) and browser smoke (`0` console/hydration/5xx errors). `W35-05` achieved `0` deadlocks under 8-way real PG16 upload+promotion and `0` duplicate-key errors under 6-way symmetric KCR persistence with `100%` HITL lock preservation.
- **README & Hygiene Sync (`W35-10B`):** Applied README cleanup in `wave35-sag/README.md` & `wave35-sag/SAG/README.md` (`CLM-062` `decision_provider="disabled"`, upstream `Zleap-AI/SAG` attribution banner, legacy stack deprecation) and fixed `NB-S3-03` trailing whitespace in `wave35-dataset/BENCHMARK_RUNS.md`.

---

## 5. Mandatory Preserved Epistemic Hold Gates

- **`HUMAN_REVIEW_NOT_EXECUTED`:** Blinded dual-rater human review of `16_HUMAN_REVIEW_WORKSHEET.csv` (`465` rows, `0` filled human ratings).
- **`HUMAN_STUDY_NOT_EXECUTED`:** Controlled human handover study (`22_HANDOVER_STUDY_PROTOCOL.md`, `N >= 12` participants).
- **`B4` (External Microsoft GraphRAG) = `NOT_EVALUATED`** and **`B5` (Standalone Upstream `zleap-sag==0.12.0`) = `NOT_EVALUATED`**.
- **Paid LLM E2E & Judge Re-Evaluation (`C1`/`C2`/`C3`) & Live Ent-4 Conflict Timeout Rate:** `BLOCKED_BY_PAID_API_APPROVAL` under `DEC-W35-001` (`$0.000000` cumulative Wave 3.5 paid spend; exact runnable commands documented in `WAVE35_SAG_HARDENING/reports/10_W35_09_BENCHMARK_COMPARISON.md`).
