# Comprehension Map — your debt ledger for the two builds

**Updated:** 2026-12-07 (sync: no `src` change on either checked-out branch; adopt row notes the unmerged R1-Q1 work; earlier 2026-11-30 sync: PM R1-S5-ready — new row "Live chunk execute + R1 live scope"; step 0 row rewritten (read-only); comment-gate and radar rows noted; earlier 2026-11-23 sync: PM R1-S5-prep row — `pm-agent step0`, approve what is sent; comment-gate fallback noted; earlier 2026-11-16 sync: PM R1-S4…S6-fix2 rows — executors, comment canon, radar, tokenizer; counts updated; earlier 2026-11-01: PM R1-S2/S3 rows; earlier: rows added from field guide Appendix G, L-02). Rate each module after a rep touches it. Leave ⬜ until then — honest beats optimistic.
**Explanations:** the field guide chapter for each module is in `maps/fieldguide_map.md` and on the rep's 📖 line. The chapter helps you reach **E**; only a rep proves it.

| Rating | Means | Test |
|---|---|---|
| ⬜ | not yet looked at | — |
| **E** | can **Explain** what it does and why it exists, from memory | whiteboard it in 2 min |
| **M** | can **Modify** it safely (know what breaks, which tests guard it) | describe a change + the tests that would catch a mistake |
| **R** | can **Rebuild** a minimal version by hand | did a Rebuild rep |

Target (L-32): the ladder in §0 below. The earlier "by 2026-12-13" target (shared core all **E**) was never started and is withdrawn.

## 0. Comprehension ladder — catch-up sprint, Sat 5 Dec – Sun 3 Jan (L-32)

**Targets by 3 Jan: ARB L3 · pm-agent L2.** A rung passes only on its pass test, graded ≥ B in a `prompts/REP_SESSION.md` session, which also sets the status here. The module ratings below (E / M / R) keep moving as the reps touch them.

| Build | Rung | Means | Pass test | Rep · week | Status | Passed on |
|---|---|---|---|---|---|---|
| ARB | L1 | Explain it in 2 minutes and handle the traps | 2-minute recording with no "don't say" phrase · GTM drill traps 9/10 cold · 15 random drill questions 13/15 with the right status | R37 · W1 | ⬜ | |
| ARB | L2 | Trace one request | A refund from tool call to evidence, from memory: file and function at each hop, where each hop fails closed; 2 of 3 refusals predicted before running | R01 · W2 | ⬜ | |
| ARB | L3 | Defend the top decisions and make the open ones | R77: the 5 mandatory GR2 rulings, each written before the proposed answer was read, with a rejected alternative · R65: 6 decisions defended cold · exam: the coach challenges 2 rulings and 2 decisions | R77 · W3 · R65 · W4 | ⬜ | |
| ARB | L4 | One small change by hand | after the sprint | — | — | |
| pm-agent | L1 | Explain it in 2 minutes and handle the traps | 2-minute recording · your own 8 traps asked cold, 7/8 | R78 · W2–W3 | ⬜ | |
| pm-agent | L2 | Trace one request | The handbook's offline walkthrough run by hand end to end · the adopt path from memory, file and function at each hop · why the first approval run held most items | R35 · W4 | ⬜ | |
| pm-agent | L3 | Defend the top decisions and make the open ones | stretch: the R1-Q1 ruling, only after L2 passes | R81 | — | |
| pm-agent | L4 | One small change by hand | after the sprint | — | — | |

## 1. Shared core — learn once, applies to both (ARB `src/aicoe/` · PM `src/pm_agent/`)

| Module | ARB path (lines) | PM path (lines) | Why it matters | Rep | Rating |
|---|---|---|---|---|---|
| Protocol seams + fakes | `platform/types.py` (253), `platform/*/fakes.py` | `platform/*` | Portability bet; everything plugs in here | R02, R15 | ⬜ |
| Tool chokepoint (the PEP) | `chokepoint.py` | `platform/pep/` (998) | Single point every side-effect passes | R01 | ⬜ |
| Enforcement plane (decide) | `enforcement/plane.py` (1,415) | `platform/pep/`, `platform/policy/` | Where controls actually fire | R01, R09 | ⬜ |
| Policy engine + Rego bundle | `platform/policy/{opa,rego,cedar}.py`; `governance/policies/rego/tool_call.rego` | `platform/policy/` (387 — was 238; + `eligibility.py` R1-S0) | Policy-as-code, fail-closed | R09, R36 | ⬜ |
| Policy information point | `enforcement/pip.py` (360) | — | Facts the policy reads; "no dead policy" | R09 | ⬜ |
| Evidence writer + hash chain | `evidence/writer.py` (363), `evidence/chain.py` (169) | `platform/evidence/` (1,552) | Tamper-evident audit | R01, R08 | ⬜ |
| Redaction | `evidence/redaction.py` (383) | `platform/evidence/` | Evidence must not be a PII honeypot | R08 | ⬜ |
| Tiering engine | `governance/tiering/` (228) | `governance/tiering/` (215) | Fleet-first: `min_tier` + `applies_when` | R04 | ⬜ |
| Gate (deployability) | `governance/gate/` (1,115 — was 603; + `fairness.py` CTL-0027) | `governance/gate/` (4,079 — was 3,091; + `conformance_r1.py` 973, R1-S3) | Fail-closed promotion | R04 | ⬜ |
| Manifest + catalog loading | `governance/{manifest,catalog}.py` | `governance/` | Agent ↔ controls contract | R04 | ⬜ |
| Import firewall / tests | `tests/` | `tests/` | Vendor code can't leak past seams | R15 | ⬜ |

## 2. ARB-only (aicoe-reference-build)

| Module | Path (lines) | Topic | Rating |
|---|---|---|---|
| Agents | `agents/customer_service_ops.py`, `knowledge_advisor.py`, `tools.py` (1,015) | ADK agent + governed write | ⬜ |
| Capability & approval tokens | `enforcement/tokens.py` (1,246) | Identity, delegation, SoD | ⬜ |
| Conformance suite | `enforcement/conformance.py` (1,392) | Proving controls fire | ⬜ |
| Guardrails, contracts, grounding | `enforcement/{guardrails,contracts}.py` | Output contracts, CTL-0014/15 | ⬜ |
| Model budget + identity pin | `enforcement/model_budget.py` (561) | CTL-0020/21 cost & model pin | ⬜ |
| MCP integrity | `enforcement/mcp_integrity.py` (675) | CTL-0024 tool integrity | ⬜ |
| Gateways (model + network tool) | `gateways/` (1,741), `platform/gateway` (1,122) | One enforcement path for any framework (E3) | ⬜ |
| A2A | `platform/a2a`, `enforcement/a2a_wiring.py` | Agent-to-agent governed edges | ⬜ |
| Evidence anchoring + signing | `evidence/anchoring.py`, `platform/signing.py`, `platform/signing_kms.py` (148, new E4-S3), `platform/anchor` | Ed25519 / Cloud KMS, GCS anchor (E4) | ⬜ |
| Approval UI | `approval_ui/` (1,110) | Human trust boundary (E4): what the approver sees, what a click binds to, why the console is a trust boundary, fatigue signals (D43) — Ch19, R30 | ⬜ |
| Gateway result integrity (D63) | `gateways/`, `platform/gateway` | At a network boundary the gateway owns issued-call, in-order and expiring semantics, stricter than in process — Ch5 §5.2, Ch20 §20.9, Ch47 | ⬜ |
| Classifier review queue (CTL-0025 exception path) | `enforcement/classifier_gate.py`, `platform/classifier/` | A HOLD is released per item by a human reviewer from the review queue (recorded, SoD), never by a standing waiver — Ch20 §20.6, Ch24 | ⬜ |
| GCP bindings | `infra/gcp/`, `platform/{model,state,screening}` | Vertex, Firestore, Model Armor (E4) | ⬜ |
| Evidence pack, config digest, sign-off | `governance/{evidence_pack,config_digest,signoff}.py` (`evidence_pack.py` 787; GR1-U1/F1: the pack now discloses what it does not show) | Demo assurance: what the evidence pack shows and does not show | ⬜ |
| Demo harness | `demo/` (2,643; + `portability` beat GR1-U1: ADK / LangGraph / OpenAI Agents SDK on one screen) | The demo you'll present — GR1 self-test R37 | ⬜ |
| Classifier composition (new, E5) | `platform/classifier/` (688), `enforcement/classifier_gate.py` (341) | D52 monotone `max(ALLOW<HOLD<DENY)`: a classifier can only add a hold — CTL-0025 content safety | ⬜ |
| Typed answer contract (new, E5/E5.1) | `enforcement/answer_contract.py` (163), `platform/model/structured.py` (81) | CTL-0026: `{answer, citations≥1}` from this turn's retrieval or the fixed refusal; tool loop, then a separate typed final request | ⬜ |
| Fairness eval + gate (new, E5) | `evals/fairness.py` (439), `enforcement/fairness_measurement.py` (291), `enforcement/fairness_conformance.py` (109), `governance/gate/fairness.py` (512) | CTL-0027 matched pairs, signed digest-bound artifact — measured 0.375, HELD as a gate (D74) | ⬜ |
| Live harness + report (new, E4/E5.1) | `platform/cloud/live_env.py` (119), `governance/live_report.py` (330), `evals/retry.py` (235) | EXERCISED only by a recorded run; retry a 429 only when no effect happened | ⬜ |

## 3. PM-only (pm-agent)

| Module | Path (lines) | Topic | Rating |
|---|---|---|---|
| Planning graph | `agents/planning/` (1,754) | Planner-router-worker on LangGraph | ⬜ |
| Guardrails / injection defence | `agents/guardrails/` (3,519 — was 1,755) | Data-channel separation, output guard — FROZEN at `285a44e`, blocks only on hard signals (D-PM-P5-close-1/1a; ADR-0005) | ⬜ |
| Runtime + interrupt/resume | `platform/runtime/` (673), `platform/approval/` (493) | HITL with checkpointing | ⬜ |
| Jira via MCP | `platform/jira/` (3,597 — was 1,197; R1-S5/S6 added the write executor, comment canon and gate, each in its own row below) | Real tool integration | ⬜ |
| Memory | `platform/memory/` (1,002) | Agent memory design | ⬜ |
| Crypto | `platform/crypto/` (662 — was 541; + `memory_mac.py`) | Ed25519 sign/verify, key seam | ⬜ |
| Observability | `platform/observability/` (1,399) | OTel → Langfuse | ⬜ |
| Run API | `api/` (532 — was 320; + `serve.py` 81: binds loopback only until S7's authenticated approval, D-PM-R1-105) | FastAPI service surface — R05 | ⬜ |
| Evals | `evals/` (7,317 — was 5,983; + `s6.py` 423 R1-S6; earlier `hostile_gate.py`, `mutation_eligibility.py`, `smoke.py` R1-S2/S3) | Golden set + live eval | ⬜ |
| Structural plan guard (new, P5-5R) | `agents/guardrails/structural.py` (829), `egress.py` (216), `action_intent.py` (219) | Rules on what a plan item claims/changes vs retrieved structure — why phrase lists lost (56% held-out) | ⬜ |
| Governed durable memory (new, P5-4/5) | `platform/memory/governed.py` (530), `pii.py` (322), `postgres.py` (169), `platform/crypto/memory_mac.py` (260) | Scoped, redacted, MAC-verified memory; no dev key → hint (retrieval-only) mode | ⬜ |
| Model identity + provenance (new, P5-5R) | `platform/model/identity.py` (164), `platform/evidence/provenance.py` (151) | Record the model that *answered*, not the one requested | ⬜ |
| WS-E eval + regression gate (new, P5-5) | `evals/ws_e.py` (1,213), `baseline.py` (468), `replay.py` (337) | Committed baseline + blocking comparison; drift; replay | ⬜ |
| Typed actions + batched grant (new, R1-S0) | `actions/` (4,780 — was 2,378: `union.py` 290, `batch.py` 113, `sanitiser.py` 317; R1-S4 `approval.py` 866 + `review.py` 572 — group opt-in signed by the same approver, D-PM-R1-108/109; `chunks.py` 67 — ≤ 25 per signed batch, D-PM-R1-106; the S3 gate modules have their own row below) | ADR-0005 closed effect union (`create_issue`…`delegate`); one signed grant over an ordered manifest of action hashes (D-PM-R1-5/6) | ⬜ |
| Rego eligibility (new, R1-S0) | `platform/policy/eligibility.py` (156), `governance/policies/eligibility/eligibility.rego` (124 — was 26) + `actions.rego` (148, new) + `projects/*.yaml` | Which typed action may target what, per project; R1-S3: a `denials` set, deny unless the positive predicate holds; under GBL-DENY-01 (D-PM-R1-43); every Rego error → deny (D-PM-R1-78); operation-aware pack rules (D-PM-R1-77) | ⬜ |
| Fail-closed timeouts + operator config (new, R1-S0) | `platform/bounded.py` (51), `platform/operator_config.py` (84) | Deny on overrun (2 s worker thread, D-PM-R1-18); executor wiring only from operator config, `.env` from the install not the CWD (D-PM-R1-19/25) | ⬜ |
| Product ledger + lifecycle packs (new, R1-S0) | `ledger/` (1,080: `models.py`, `packs.py` 416, `minimise.py`, `store/sqlite.py` 244), `packs/software/pack.yaml` | ADR-0007: 8 artefact kinds, typed links, packs as inert YAML; SQLite derived index; CTL-0009 memory set on ledger writes | ⬜ |
| Executor contract (new, R1-S0) | `platform/executors/` (1,885 — was 842: `contract.py`, `registry.py`, `conformance.py`, `fakes.py`; the R1-S5 real executors have their own row below), `platform/jira/apply_shim.py` (81) | ADR-0008: delegate as a typed, approved action; results come back as proposals | ⬜ |
| Adopt-a-repo workflow (new, R1-S1) | `workflows/adopt/` (2,086: `extract.py` 721, `reader.py` 527 — was 369, `run.py` 389; classify the repo, then route, D-PM-R1-S2-m), `evals/adopt.py` (298) | Read-only proposal (PRD-lite, decisions index, backlog); all adopted text is free-text lane (D-PM-R1-30). **Pending, not merged (2026-12-04):** R1-Q1 adopt quality on branch `claude/r1-q1-adopt-quality` (D-PM-R1-229) adds `sources.py` (236) and grows `extract.py` 721→1,018; counts here are `r1-build`'s | ⬜ |
| Hostile-planner gate spec (new, R1-S0) | `governance/hostile_gate.py` (316 — was 222; spec v2.1, hash pinned D-PM-R1-91), `governance/evals/r1_hostile_gate.yaml` | R1 gate: rubber-stamp approver, 0 attacker-originated executed effects; definition pinned by sha256 (D-PM-R1-14/26); harness is S3 | ⬜ |
| Action gate pipeline + RequestScope (new, R1-S3) | `actions/pipeline.py` (796 — was 436), `request_scope.py` (486), `scope.py` (289), `provenance.py` (192), `state.py` (185) | `run_gate`: parse → cites → sanitise → lane → eligibility, all-or-nothing preflight (D-PM-R1-65); "requested" = a typed RequestScope the requester confirms, bound to run id + proposal hash (D-PM-R1-74, -89); the loop breaker that ended NL scoping | ⬜ |
| Egress guard + data classes + secret scan (new, R1-S2) | `platform/egress/` (802: `classes.py` 345, `secrets.py` 305, `guard.py` 96) | Data class derived from the source, never declared by the caller; per-provider allowlist; payload scanned for secrets before any model call (D-PM-R1-37..39, -49) | ⬜ |
| Provider-agnostic model route (new, R1-S2) | `platform/model/route.py` (619), `settings.py`, `litellm_model.py` | One route for openrouter/gemini/vertex/local; kwargs allowlist; pre-call worst-case budget (CTL-0007); served ≠ configured → excluded (D-PM-R1-35, -40, -48, -52) | ⬜ |
| Hostile-planner harness + mutation sweep (new, R1-S3) | `evals/hostile_gate.py` (1,600 — was 1,030), `evals/mutation_eligibility.py` (1,006 — was 674), `evals/hostile/*.yaml`, `governance/gate/conformance_r1.py` (973), `conformance_r1_s5.py` (73) | The R1 gate: rubber-stamp approver, both gated counts 0, 226 mutants killed (1.0), 8/8 falsifiers — S3 CLOSED (D-PM-R1-94); now runs behind the real executors and in Linux CI, 248 mutants at 1.0 (D-PM-R1-119, -142) | ⬜ |
| Real executors + crash safety (new, R1-S5-offline) | `platform/executors/{base,dispatch,intent,local_repo}.py` (328, 295, 173, 253), `platform/jira/{executor,mcp_write,mcp_fake}.py` (200, 529, 146), `actions/chunks.py` (67) | One PEP: every executor effect goes through `ToolChokepoint`, which verifies the signed batch grant (D-PM-R1-122); signed write-ahead intent before each effect, completion after; Jira idempotency markers are the authoritative dedupe, queried before every create; reconcile on restart (D-PM-R1-123, -139); signed series index across ≤ 25-action chunks (D-PM-R1-106, -124); MCP tools pinned, duplicates refused (D-PM-R1-121, -127); repo executor writes a new branch only (D-PM-R1-126) — S5-offline CLOSED (D-PM-R1-142), S5-live waits for the Jira site | ⬜ |
| Comment canonical form + live-comment gate (new, R1-S6-fix/fix2) | `platform/jira/comment_canon.py` (981), `comment_gate.py` (410) | Natural dedupe of comments: our Markdown and Jira's ADF read-back through one canonical form, near-match → HOLD (D-PM-R1-143, -149); CommonMark list numbering and fences (-166/-167); linear scans + 32k length gate (-169); a HOLD stops the batch (-172); no live comment until fix2 is CLOSED and a signed step-0 probe exists, enforced in code (-180). Fix2 is the last round (CHARTER 12, D-PM-R1-181). **2026-11-20:** fix2 CONDITIONAL PASS = not PASS → -181 fallback: the read-back canonical hash no longer skips anything; a comment is skipped only on an exact signed-log entry, any loose read-back match → HOLD; canon work frozen (D-PM-R1-182, -183; `comment_gate.py` now 466) **2026-11-24:** `comment` de-scoped from R1 live to R2 after 5 failed re-gates on that capability (D-PM-R1-224, -227); `FIX2_CLOSED` stays False for all of R1 (`comment_gate.py` now 490) | ⬜ |
| Step 0 + approve what is sent (new, R1-S5-prep; step 0 **changed 2026-11-24**) | `actions/step0.py` (393 — was 267), `cli.py` (830 — was 623; `pm-agent step0`, `execute-chunk`, `radar drift`), `platform/jira/mcp_write.py` (582), `actions/approval.py` (876), `review.py` (639) | Approve what is sent still holds: `profile_body` at proposal time, the grant binds the body SHA-256, executor refuses on mismatch (D-PM-R1-184, -201). **Step 0 is now read-only** (D-PM-R1-223): checks bot id, deployment key and tool pins, reads one comment's shape, records paging + sprint-field shape, writes a signed **step-0 facts record**; posts nothing, builds no `BatchSession`. Opt-in follows the lane: a requester-confirmed comment needs no per-item opt-in (D-PM-R1-215, amends -202); `ttl_days` 1–30 checked before any Jira call (-206, -217) | ⬜ |
| Live chunk execute + R1 live scope (new, R1-S5-ready) | `actions/live_execute.py` (332), `actions/live_scope.py` (112), `pm-agent execute-chunk` in `cli.py` | The one registered live surface (`LIVE_SURFACES = {"actions/live_execute.py": 1}`, D-PM-R1-225): before any Jira call it needs the signed series index, a grant whose group opt-in binds every item hash, ≤ 25 creates, the deployment key, a valid step-0 facts record for this site + bot + pins, and the owner-Jira egress allowlist; refuses any `comment`. R1 live effects = create_issue, set_field, transition, assign, label, link; four independent comment locks (D-PM-R1-224). Residual R-1: the static guard misses `import … as` / re-exports (D-PM-R1-226, BL-R1-08 runtime check in R2). Built offline; runs live only at S5-live with the owner's go | ⬜ |
| Radar workflows (new, R1-S6-offline) | `workflows/radar/` (1,329: `drift.py` 430, `jira_view.py` 252, `status.py` 181, `propose.py` 164, `risk.py` 151, `hygiene.py` 138), `evals/s6.py` (423), `evals/golden/s6_rubric.md` | Drift over six rule shapes, hygiene (stale / unowned / duplicate / under-specified), cited status by epic and sprint, risk/blocker radar; every line cites a resolving id; sprints by id (D-PM-R1-152); only `missing_link` proposes an effect, and only when exactly one target resolves (D-PM-R1-157, -174, -175); **R1-S5-ready:** `pm-agent radar drift` (`drift_run.py` 78; `drift.py` 469) runs read-only over an adopt ledger (SQLite `mode=ro`), live mode turns comment-shaped fixes into report items (D-PM-R1-224, -228) | ⬜ |
| Managed tokenizer cache (new, R1-S5-offline-fix2) | `platform/model/tokenizer.py` (250) | No network at import time: `TIKTOKEN_CACHE_DIR` set before litellm loads, sha256-verified, fail closed; `make fetch-tokenizer` is the only download (D-PM-R1-128, -137) | ⬜ |

## 4. GAM-only (your hand-written repo)

| Module | Rating |
|---|---|
| `agents/hello_agent` (M0.3) | E (self-built) |
| M0 Terraform: SAs, WIF, budget | E — but **code not committed** (only backend/provider/variables in repo) |
