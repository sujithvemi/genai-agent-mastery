# SPEC lane — directing coding agents from your own specs (L-31)

**Updated:** 2026-12-04 · **Consume:** *Architect's Field Guide* Ch56 "Spec-driven development with coding agents" (Part XI) · **Log:** `spec/MEASURES.md` · **Decision:** L-31

## Why this lane exists
The question was: "Will I become good at spec-driven development with the current learning map?" The answer was **no**:
- The map had one 60-minute glance at SDD tools (LL3) and one deep dive on what pm-agent should emit (LL-D2). Both are about the *tools*, not the *skill*.
- Both builds use a spec-first loop (T1 kit → T2 build → T3 validate), but T1 (Claude) drafts the kits and you approve them. Approving a spec and writing one are different skills.
- The Ship lane forbids AI-written core logic by design (SH1), so it builds the hand-coding skill, not the directing skill.

This lane practises the other half: **you write the spec and the checks; a coding agent builds; the checks decide.**

## What "good at SDD" means here (exit criteria)
1. At least 10 pieces of work logged in `spec/MEASURES.md`, with first-pass acceptance on at least 4 of the last 5 (an assumption you can change once you see your numbers).
2. Shadow specs written for at least 2 real build stages before reading T1's kit, each with a written diff (R69).
3. A one-page steering file for GAM whose most important rule is also enforced by a hook or a CI check (R70).
4. One feature built test-first from EARS requirements, with a property test and a falsifier that goes red (R71).
5. One change shipped as a spec delta, with requirement ids traced into tests (R73).
6. A written tool verdict from the bake-off: what you would standardise on, and why (R72).
7. The R1 fix-round analysis and your answer to "what would you cut from R1_kit?" (R74).
8. A policy for AI-written code in GAM (R75), and one parallel-agents run through an integration gate (R76).
9. Ch56's Prove-it questions defended at B or better.

## Rules
- **SP1 You write the spec.** Claude may critique it (list ambiguities, missing cases) but does not draft it. The agent builds from your text.
- **SP2 Checks before code, never by the builder.** Scenario tests, a property where one fits, and one falsifier are written before the build, by you or by a separate agent you direct. The builder may not edit them or the spec; it stops and asks.
- **SP3 Size first.** Choose the spec weight (none · paragraph · page · kit) from Ch56 §56.10 before writing, and record it.
- **SP4 Log every piece** in `spec/MEASURES.md`: first-pass acceptance, clarifications, fix rounds, review minutes, escaped defects (checked two weeks later).
- **SP5 Where you practise.** Ship-lane boilerplate only (SH7: Dockerfile, Terraform skeletons, CI YAML — never the agent's core, SH1); learning-system tooling outside the agent in GAM `tools/` (not under SH1); bake-offs in GAM `labs/spec_bakeoff/`; shadow specs in `learning/spec/shadow/`. The build repos stay read-only (R6).
- **SP6 Synthetic or personal data only** (L-27).

## Modules and reps

| Module | Rep | Skill | Practice | When | 📖 Read |
|---|---|---|---|---|---|
| SPEC-1 | **R68** | Spec anatomy: the nine elements, EARS, scenarios, a frozen contract, decision rights | Spec a learning-system linter (`tools/next_lint`), write its tests first, have Claude Code build it in plan mode → `reps/R68_spec_kata.md` | Ship S1 (supporting rep) | Ch56 §56.3–56.4 |
| SPEC-2 | R69 | Shadow spec: drafting what T1 drafts | Before reading the next phase kit (pm-agent R2, or ARB's next stage), write objective, non-goals, contracts to freeze and an acceptance checklist (≤ 2 pages) in `spec/shadow/`; then read the kit and write the diff: what T1 froze that you didn't, which checks you missed, what you would cut | When a build emits a kit (the weekly sync flags it) | Ch56 §56.5 · Ch34 §34.4, §34.9 |
| SPEC-3 | R70 | Steering files, skills and hooks | One-page `AGENTS.md` for GAM, each rule with its reason; a fresh session explains it back; one deliberate violation request; the top rule also enforced by a hook or CI check | Ship S1 | Ch56 §56.6 · Ch16 §16.1 |
| SPEC-4 | R71 | The executable half | EARS → pytest scenarios + one Hypothesis property + one falsifier, all before the build; `mutmut` on the result | Ship S2 | Ch56 §56.7 · Ch24 §24.3–24.5 |
| SPEC-5 | R72 | Tools compared (absorbs LL3) | The same small feature through Spec Kit, OpenSpec and Kiro (plan mode as the baseline), 3-hour timebox, in GAM `labs/spec_bakeoff/`; record words of artefacts, clarifications, time, first-pass acceptance; write the verdict | After R68 and R71 | Ch56 §56.9–56.10 |
| SPEC-6 | R73 | Keeping specs alive | Change R68's tool through a delta (ADDED / MODIFIED / REMOVED), agent implements, archive, requirement ids in test names, no drift | Ship S4 (can be its "one upgrade") | Ch56 §56.8 |
| SPEC-7 | R74 | Review economics (Defend) | Classify every R1 fix round (S2-fix … S5-prep fix2) by root cause: spec gap, spec ambiguity, agent ignored spec, verification gap; kit words per stage vs files changed; answer "what would you cut from R1_kit, and what would you keep?" | Any rep slot | Ch56 §56.5, §56.10 |
| SPEC-8 | R75 | Governing AI-written code (Defend + design) | Provenance, review depth by path, dependency rule, protected paths, permissions for GAM; compare with ARB `AGENTS.md` and PM `CLAUDE.md` | After R70 | Ch56 §56.12 · Ch34 §34.9 |
| SPEC-9 | R76 | Scaling out | Two tasks from one spec in two git worktrees with two agent sessions, disjoint files, one integration gate; note what the spec should have said | After Ship S2 | Ch56 §56.11 |

## Measures (what `spec/MEASURES.md` records)
- **First-pass acceptance** — the first complete build passed all your pre-written checks (y/n).
- **Clarifications** — questions the agent asked in Clarify, plus ones it should have asked (found at review).
- **Fix rounds** — build → check → fix cycles until accepted.
- **Review minutes** — your time reading the spec's checks and the diff after the build.
- **Escaped defects** — problems found after merge, filled in two weeks later.
- Context: spec weight, spec words, tool, agent. A ratio of spec words to changed lines is a smell, never a target.

## Cadence
- **During the Ship lane:** R68 and R70 are S1 supporting reps, R71 an S2 supporting rep, R73 can be S4's upgrade; R69 replaces a rep whenever a build emits a kit (R2: learning follows focus); R74 and R75 take spare slots.
- **After the Ship lane exits:** the cycle becomes **3 OWN : 2 SYSTEMS : 1 MODEL : 1 SPEC**, PROVE monthly (L-31).
- **Lane done:** when the exit criteria above are met; then SPEC drops to one rep a month (a shadow spec or a bake-off refresh).

## Links to other lanes
- **Ship (L-30):** SH7 — anything Claude builds for the learning agent is periphery and is built from your written spec with checks first. Core stays hand-written (SH1).
- **LANDSCAPE:** retired (L-32). LL3 lives on as R72; LL-D2 (what pm-agent should emit or consume) went to the archive with the lane, and R72's notes can feed the strategy thread instead.
- **TECH:** TC-19 in `maps/technology_track.md` lists the SDD tools; the bake-off is R72, not a T-lab.
- **OWN:** R69 and R74 read the builds' kits and decision logs — the best Trace material you have for how a spec was written and where it leaked.
