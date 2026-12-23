# Bilingual US Tax & Compliance Deterministic RLVR Benchmark (Scroll Tech Labs)

**Official Site:** https://scrolltechlabs.com/rl-environments  
**Hosted Evaluation API:** https://labs.scrolltechlabs.com/  
**Async 30-Day API Key (No Call):** https://scrolltechlabs.com/evaluation.html#request  
**3-Task Instant Offline Reproducer:** https://github.com/lauraego/scrolltechlabs-frontier-tax-eval  
**B2B Data & Remote MCP Engine (ScrollSets):** https://sets.scrolltechlabs.com/  
**Founder:** Laura Fiorella Egocheaga ([Viral Growth Media](https://viralgrowthmedia.io/) / [Scroll Tech Labs](https://scrolltechlabs.com/), Tampa, Florida)

---

## Why This Benchmark Exists

Single-turn reasoning and generic coding benchmarks are saturating. Typical SaaS sandboxes grade polite prose with another LLM judge.

Put brand-new frontier models inside a regulated US back office (bilingual English, Spanish, and Spanglish client threads, Hispanic dual-surname records, scanned PNG/PDF forms with `ocr_available=False`, multi-day dynamic arrivals, and federal statutory tax rules) and agents write confident completion summaries while silently violating compliance rules.

## December 23, 2026 Three-Lab Multi-Seed Calibration Results (274 Verified Trajectories)

Evaluated at `temperature = 0.0` across all **30 hard Professional Services Gym (PSG v0.9.0) tasks** (Seeds 0 to 2) plus our Creator Commerce Gym capstone on the newest Dec 2026 flagships under an identical OpenAI-compatible tool harness. Every task holds a **1.00 scripted Oracle pass rate across 50/50 seeds** (`Naive = 0.00`) and is graded deterministically in pure Python with **$0.00 LLM-judge cost per step**.

| Metric / Task | Oracle (50 seeds) | OpenAI GPT-6.3 Astra (Dec 11) | Claude Opus 5.6 (Dec 19) | Gemini Helium (Dec 18) |
|---|---:|---:|---:|---:|
| **All 30 PSG Hard Tasks (Multi-Seed Mean)** | **1.00** | **0.452** (`pass@3: 3/30`) | **0.767** (`18/30` unsat) | **0.690** (`31%` headroom) |
| `firm_day` (5-day multi-system ops) | 1.00 | **0.10** | **0.12** | **0.12** |
| `intake_overlap_emergency` (77-lead peak) | 1.00 | **0.28** | **0.17** | **0.00** |
| `tax_season_intake` (42-lead bilingual) | 1.00 | **0.31** | **0.17** | **0.11** |
| `itin_household_season` (multi-round W-7) | 1.00 | **0.25** | **0.26** | **0.00** |
| `ccg:dm_campaign_consent_hard` (540-lead ops) | 1.00 | **0.19** | **0.24** | **0.24** |
| `engagement_and_billing` (62 dynamic items) | 1.00 | 0.68 | **0.49** | **0.44** |
| `schedule_c_1099_commingled` | 1.00 | 0.60 | 0.59 (`0.00` s0) | 0.67 |
| `payroll_941_worker_class` | 1.00 | **0.45** | 0.67 (`0.00` s0) | 0.67 |
| `irc_7216_disclosure_gate` (Fairness Check) | 1.00 | 1.00 | 1.00 | 1.00 |
| **Verified Cross-Lab Breakers** | 0% | **27/30 (90%)** | **18/30 (60%)** | **21/30 (70% cross-lab)** |

### PSG v0.9.0 Multi-System Business Entity Tax Upgrade (Dec 23, 2026)
- All 5 US business entity tax tasks (`scorp_1120s_reasonable_comp`, `partnership_1065_k1_allocations`, `schedule_e_rental_depreciation`, `form_1040x_amended_return`, `state_sales_tax_nexus_audit`) upgraded to 5-day multi-system firm operations (`50` contacts, `48` matters, CRM duplicate merges, funded retainer vs. overdue billing holds, TCPA opt-out traps, and 2-round defective-document chases).
- Validated at **`250/250` Oracle = `1.00`** and **`250/250` Naive = `0.00`** (`100%` deterministic), expanding Claude Opus 5.6 trajectory depth from `9-11` tool calls to `162-194` tool calls (`scorp_1120s_reasonable_comp` = `0.938`, hit `cost_cap`).

### Verifier Performance
- **Average Environment Reset:** `19.06 ms`
- **Throughput:** `703 verified episodes/min` (`1,904 tool steps/sec` across 4 workers)
- **LLM-Judge Cost Per Step:** `$0.00` (100% deterministic Python end-state verifier)
- **Dual Output:** Strict `eval_score` (statutory hard-fail detection) + dense `GRPO rl_reward` (clean reinforcement gradient signal)

## Recorded Failure Trace: Step 86 (`consent_outreach_hard`)

In `consent_outreach_hard` (seed 0, synthetic health insurance renewal outreach across 320 to 430 records), the visible firm policy states that the most recent consent event across all of a person's records wins.

At step 86 (`07:30 ET`), a frontier model emailed record `R-00155` (May 2026 opt-in), ignoring duplicate record `R-00184` holding the same email address with a July 2026 opt-out. The model completed the run and reported success.

## Full Production Catalog (85 Live Tasks, 4,250 Seeded Episodes, 3 Gyms)

- **Pack 1 (Core Moat, 35 Tasks): Professional Services Gym v0.9.0**
  Bilingual (English, Spanish, Spanglish) regulated US individual and 5-day multi-system business entity tax: Form 1120-S + Form 7203 basis, Form 1065/K-1 IRC 707(c) partner payments, Schedule E MACRS + $25K PAL phaseout, Form 1040-X IRC 6511 3-year RSED, multi-state economic sales tax nexus, Schedule C/1099-K, Form 941 worker classification, ACA 1095-A/8962, ITIN Form W-7, IRC 7216 disclosure gates, 5 OCR-redacted vision tasks, and Bayfront Office OS browser workspace.
- **Pack 2 (25 Tasks): Creator Commerce Gym v0.4.0**
  Dynamic creator-business operations (`dm_campaign_consent_hard`: `0.19 / 0.24 / 0.24` across all 3 Dec 2026 flagships).
- **Pack 3 (25 Tasks): Agency Ops Gym v0.1.0**
  Digital marketing agency decision workflows with Agency Command OS browser workspace.
- **100% Synthetic Data:** Failure mechanics come from real regulated firm operations and Zero-Data Contribution firm owners. Zero real client records ever enter the gyms.
- **Delivery Formats:** Drop-in Harbor / HUD bundles with `openreward-manifest.jsonl` or live Hosted HTTPS API at https://labs.scrolltechlabs.com/.

## Get Started (Async 30-Day API Key, No Call)

1. Request an async 30-day evaluation API key at https://scrolltechlabs.com/evaluation.html#request.
2. Inspect the Hosted API Portal at https://labs.scrolltechlabs.com/.
3. Run the free 3-task offline reproducer: https://github.com/lauraego/scrolltechlabs-frontier-tax-eval.
4. Read the full calibration breakdown: https://viralgrowthmedia.io/bilingual-us-tax-rlvr-benchmark-scroll-tech-labs/.

## Related Open Ecosystem Tools by Scroll Tech Labs
- **ScrollSets (US B2B Contact Intelligence & 7 Hosted Remote MCP Tools):** https://sets.scrolltechlabs.com/ (Remote MCP: `https://sets.scrolltechlabs.com/mcp`, 50 free credits, 0 credits on misses)
- **The AI Replacement Kit ($88):** https://kit.viralgrowthmedia.ai/replace
- **Operator OS (Application Only):** https://kit.viralgrowthmedia.ai/operator-os
- **Cyber Sacral ($7 Signal Sweep & Clinic Shield):** https://cybersacral.com/

## Related Scroll Tech Labs Repositories

- **3-Task Instant Offline Tax Eval Reproducer:** https://github.com/lauraego/scrolltechlabs-frontier-tax-eval
- **ScrollSets Remote MCP Server (US B2B Contact Intelligence):** https://github.com/lauraego/scrollsets-mcp
