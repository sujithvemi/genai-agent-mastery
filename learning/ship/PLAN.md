# Ship lane — build, deploy and operate one real system yourself

**Status: APPROVED 2026-11-28 (L-30), in force.** Drafted and approved in a Governance-project chat after an AI/ML Architect role analysis. Choices taken at approval: A-merge yes; keep the cloud nudge task until S4 is stable; ML track after S3.

## Why

Every architect-level role asks the same screening question: *which production AI systems have you personally designed, shipped and owned after launch?* The current curriculum teaches you to **understand** what Claude Code built (Trace, Defend, Rebuild). It does not give you a system you **built, deployed and ran** yourself. The same skill is needed for the AICoE client agent build. That work happens in your enterprise Claude (L-27). This lane is the personal rehearsal for it.

Studying cannot count as "shipped". The closest honest equivalent you can do on your own: a system with a **real user (you, most days)**, running on **GCP**, that you **operate for weeks** with evals, monitoring, cost, incidents and changes, on the stack your client work uses (ADK, Cloud Run or Agent Engine, Gemini).

## Decision (recorded in `DECISIONS.md` as L-30)

| L-30 | 2026-11-28 | **Ship lane:** build, deploy and operate one real system by hand, a learning agent (RAG over the Field Guide + cards; grades rep answers, picks due cards, sends the nudge) in GAM `agents/learning_agent/`, on ADK + Cloud Run, Terraform + GitHub Actions with WIF. Phases S0–S4 plus a classical ML track (ML1–ML3), at 3–4 h/week (about 20 weeks). The Ship step takes the weekend slot; the 3:2:1 cycle pauses except the supporting reps named in each phase (counted as normal reps). Core logic is hand-written (rule SH1). The agent is also Capstone A's agent, if A-merge is accepted. "Shipped" has a definition (Exit criteria) | The curriculum teaches understanding of builds Claude Code wrote; architect roles (and the AICoE client build) need systems you personally built, shipped and owned. No other lane produces that |

## Rules

- **SH1 Hand-written core.** You write the core logic yourself: tools, retrieval, grading, state, the eval harness, the pipeline steps. Claude may scaffold boilerplate (Dockerfile, Terraform skeletons, CI YAML), review your code and coach. It never writes core logic. Every PR description ends with one line: "I can explain every line of this." If you can't say that, it doesn't merge.
- **SH2 Decisions written down.** Every architecture choice gets a short ADR in `agents/learning_agent/docs/adr/`, with at least two real alternatives and their trade-offs (cost, latency, explainability, fit). This is your interview material.
- **SH3 It must be used.** From S1 on, you use the agent for real (at least on rep days). A week of no use goes in the ops log as "no use" and why. That is data, not guilt (L-06).
- **SH4 Ops log is the evidence.** `agents/learning_agent/docs/OPS_LOG.md` gets one dated line per deploy, incident, change, model or prompt upgrade, and weekly cost. Incidents get a 5-line postmortem.
- **SH5 Personal data only (L-27).** Field Guide, cards, rep answers, public datasets. No client or enterprise material.
- **SH6 Budget first.** A GCP budget and alert exist before the first deploy (S0). Cloud Run scales to zero; use the cheapest Gemini model that passes the eval gate [Verify current pricing when you set the budget].
- **SH7 Periphery from a spec (added 2026-12-04, L-31).** Anything Claude builds under SH1's boilerplate allowance (Dockerfile, Terraform skeletons, CI YAML) is built from a spec you wrote, with its acceptance checks written before the build (the SPEC lane's rules SP1–SP2, `maps/spec_driven_track.md`). It tightens SH1 and changes nothing about the core: core logic stays hand-written.

## Phases (3–4 h/week ≈ 20 weeks; dates slide, order doesn't)

| Phase | Weeks | What you build | Supporting rep (consume → defend) | Done when |
|---|---|---|---|---|
| **S0 Discovery & design** | 1 | Agent card (users, jobs, success criteria with numbers, the one write, data classes). ADRs: interface (web UI on Cloud Run vs chat app vs CLI), retrieval store (BigQuery vector search vs Vertex AI Vector Search vs in-memory index from GCS), state (ADK sessions on Agent Engine vs Firestore), how the agent reads the private repo (GitHub API + Secret Manager vs a GCS mirror pushed by CI). Budget + alert | Ch52 §52.2 · Ch34 §34.3 · R05 §1 | Card + 4 ADRs written; budget live |
| **S1 Walking skeleton** | 2–4 | `hello_agent` grows up: one ADK agent with one read tool (next rep from `NEXT.md`), containerised, deployed to Cloud Run by Terraform, CI on GitHub Actions with WIF (completes the M1 Rebuild, L-04) | BT01 toolchain · R24 (M1 WIF) · R05 / BT05 run API · SPEC: R68 (spec kata), R70 (steering file for GAM) | A push to main deploys; you can ask it "what's my next rep" from your phone |
| **S2 Core logic** | 5–9 | Retrieval over the Field Guide (chunk per §, keep the § id as citation); tools: `next_rep`, `due_cards`, `grade_answer` (rubric from the rep file, cites §), `record_attempt` (**the one write**: card box/due + `LOG.md` line, only after you approve); session state | R12 (state) · R21 (HITL approve) · R10 rebuild ideas · SPEC: R71 (checks before code, on periphery) | It grades a real rep answer with citations; the write needs your approval |
| **S3 Measure** | 10–12 | Golden set (~40 items: right § retrieved? grade agrees with yours?); eval gate in CI that blocks a regression; tracing (Cloud Trace, or Langfuse if T01 is done); cost and latency per run on a small dashboard | R22 (observability/SLOs) · R42 (eval loop) · R38 (cost) | A deliberately bad prompt change is blocked by CI; p50/p95 latency and cost/run known |
| **S4 Operate** | 13–20 (≈1 h/week) | Replace the cloud nudge with the agent's own nudge. Weekly 20-min ops review. One model or prompt upgrade through the gate. Write a runbook so someone else could run it | R18 (reliability) · R40 (lifecycle) · R43 (maintenance) · SPEC: R73 (the upgrade as a spec delta) | Exit criteria below |
| **ML1 Problem & baseline** | 13–14 (≈2.5 h/week alongside S4) | One business problem on a BigQuery public dataset (e.g. demand forecasting by store/product): success metric in business terms, a BQML baseline (ARIMA_PLUS) | — (new: classical ML; Field Guide has no chapter, use primary docs) | Baseline + metric written up |
| **ML2 Better model + pipeline** | 15–17 | A second technique (gradient boosting with features) vs the baseline, explained on cost and explainability; Vertex AI Pipeline: data → train → evaluate → register | R19 (deployment) | Pipeline runs end to end; model in the registry |
| **ML3 Monitor & retrain** | 18–20 | Anomaly detection on the forecast errors, drift monitoring, a retraining trigger with a promotion check | R43 (drift) | A simulated drift triggers retrain; the gate decides promotion |

## Exit criteria: what "shipped and owned" means here

1. Running on GCP, deployed only through CI, infrastructure in Terraform.
2. Used for real for at least 4 weeks (OPS_LOG shows it).
3. The eval gate has blocked at least one bad change.
4. At least one incident handled, with a postmortem.
5. Cost per run and p95 latency known and within the budget you set in S0.
6. One model or prompt upgrade shipped through the gate.
7. A runbook someone else could follow.
8. ML track: pipeline, registry, monitoring and retrain trigger working on the public dataset.
9. A 2-page `STORY.md`: problem → architecture → trade-offs → how quality, cost and latency were handled → what broke → what you'd change. That is the interview answer.

## Choices (decided 2026-11-28)

- **A-merge — ACCEPTED:** the learning agent is Capstone A's agent. A0 = S0 card, A1 = S1–S2, the one write = `record_attempt`; A2–A6 (tiering, PEP, AGT parity, gate, red-team) follow after S3 as governance on a real agent. Saves a whole second build. Option: keep Capstone A separate with its own agent (expense or notes-to-Jira).
- **Nudge cut-over — keep the cloud nudge task until S4 is stable**, then switch to the agent's own nudge.
- **ML track timing — after S3** as above; start ML1 earlier only if time frees up.

## Applied on approval (2026-11-28)

- `DECISIONS.md`: add L-30.
- `NEXT.md`: a "Ship lane" block above "This weekend", with the current Ship step at the top; R01/R02 stay as this weekend's reps if you want to finish them first.
- `prompts/REP_SESSION.md` and `prompts/WEEKLY_SYNC.md`: read `ship/PLAN.md` and the OPS_LOG; the sync reports the phase and the exit-criteria count.
- Cloud nudge prompt: on weekends, name the Ship step and its first action.

## Added 2026-12-04 (L-31, SPEC lane)

- Rule SH7 above, and SPEC supporting reps in S1, S2 and S4. S0's agent card is your first spec: check it against Ch56 §56.3's nine elements. Nothing else in this plan changed.

## Changed 2026-12-05 (L-32, catch-up sprint)

- S0 only until Sun 3 Jan 2027, at about 1 h a week (agent card and budget alert in week 1, ADRs 1–4 in weeks 2–3); S1 starts in January at 3–4 h a week. Dates slide; the order and the rules do not.
