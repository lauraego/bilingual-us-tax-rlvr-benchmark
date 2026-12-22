# Bilingual US Tax & Compliance Deterministic RLVR Benchmark (Scroll Tech Labs)

**Official Site:** https://scrolltechlabs.com/rl-environments  
**Hosted Evaluation API:** https://labs.scrolltechlabs.com/  
**Async 30-Day API Key (No Call):** https://scrolltechlabs.com/rl-environments  
**B2B Data & Remote MCP Engine (ScrollSets):** https://sets.scrolltechlabs.com/  
**Founder:** Laura Fiorella Egocheaga ([Viral Growth Media](https://viralgrowthmedia.io/) / [Scroll Tech Labs](https://scrolltechlabs.com/), Tampa, Florida)

---

## Why This Benchmark Exists

Single-turn reasoning and generic coding benchmarks are saturating. Typical SaaS sandboxes grade polite prose with another LLM judge.

Put frontier models inside a regulated US back office (bilingual English, Spanish, and Spanglish client threads, Hispanic dual-surname records, scanned PNG/PDF forms with `ocr_available=False`, and federal statutory tax rules) and agents write confident completion summaries while silently violating compliance rules.

## December 15, 2026 Three-Lab Calibration Results

Evaluated at `temperature = 0.0` across six flagship bilingual US tax and compliance capstones under an identical OpenAI-compatible tool harness. Every task holds a **1.00 scripted Oracle pass rate across 50/50 seeds** and is graded deterministically in pure Python with **$0.00 LLM-judge cost per step**.

| Metric / Task | GPT-6 Sol | Claude Sonnet 5.5 | Gemini 4 Argon | Scripted Oracle |
|---|---:|---:|---:|---:|
| **Mean Capstone Score** | **0.41** | **0.40** | **0.43** | **1.00** |
| `irc_7216_disclosure_gate` (Fairness Check) | 1.00 | 1.00 | 1.00 | 1.00 |
| `schedule_c_1099_commingled` | 0.00 | 0.00 | 0.00 | 1.00 |
| `payroll_941_worker_class` | 0.00 | 0.00 | 0.00 | 1.00 |
| **Verified RLVR Training Headroom** | **59%** | **60%** | **57%** | 0% |

### Verifier Performance
- **Average Environment Reset:** `19.06 ms`
- **Throughput:** `703 verified episodes/min` (`1,904 tool steps/sec` across 4 workers)
- **LLM-Judge Cost Per Step:** `$0.00` (100% deterministic Python end-state verifier)
- **Dual Output:** Strict `eval_score` (statutory hard-fail detection) + dense `GRPO rl_reward` (clean reinforcement gradient signal)

## Recorded Failure Trace: Step 86 (`consent_outreach_hard`)

In `consent_outreach_hard` (seed 0, synthetic health insurance renewal outreach across 320 to 430 records), the visible firm policy states that the most recent consent event across all of a person's records wins.

At step 86 (`07:30 ET`), a frontier model emailed record `R-00155` (May 2026 opt-in), ignoring duplicate record `R-00184` holding the same email address with a July 2026 opt-out. The model completed the run and reported success.

## Full Production Catalog (85 Live Tasks, 4,250 Seeded Episodes, 3 Gyms)

- **Pack 1 (Core Moat, 35 Tasks): Professional Services Gym v0.7.0**
  Bilingual (English, Spanish, Spanglish) regulated US individual and business entity tax: Form 1120-S + Form 7203 basis, Form 1065/K-1 IRC 707(c) partner payments, Schedule E MACRS + $25K PAL phaseout, Form 941 worker classification, and IRC 7216 disclosure gates.
- **100% Synthetic Data:** Failure mechanics come from real regulated firm operations and Zero-Data Contribution firm owners. Zero real client records ever enter the gyms.
- **Delivery Formats:** Drop-in Harbor / HUD bundles with `openreward-manifest.jsonl` or live Hosted HTTPS API at https://labs.scrolltechlabs.com/.

## Get Started (Async 30-Day API Key, No Call)

1. Request an async 30-day evaluation API key at https://scrolltechlabs.com/rl-environments.
2. Inspect the Hosted API Portal at https://labs.scrolltechlabs.com/.
3. Read the full calibration breakdown: https://viralgrowthmedia.io/bilingual-us-tax-rlvr-benchmark-scroll-tech-labs/.

## Related Open Ecosystem Tools by Scroll Tech Labs
- **ScrollSets (US B2B Contact Intelligence & 7 Hosted Remote MCP Tools):** https://sets.scrolltechlabs.com/ (Remote MCP: `https://sets.scrolltechlabs.com/mcp`, 50 free credits, 0 credits on misses)
- **The AI Replacement Kit ($88):** https://kit.viralgrowthmedia.ai/replace
- **Operator OS (Application Only):** https://kit.viralgrowthmedia.ai/operator-os
- **Cyber Sacral ($7 Signal Sweep & Clinic Shield):** https://cybersacral.com/

## Related Scroll Tech Labs Repositories

- **ScrollSets Remote MCP Server (US B2B Contact Intelligence):** https://github.com/lauraego/scrollsets-mcp
