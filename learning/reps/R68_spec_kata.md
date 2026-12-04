# R68 · SPEC-1 — Spec kata: a spec a coding agent can build from

**Lane:** SPEC (Ship S1 supporting rep, L-31) · **Repo:** GAM · **Time:** 60–75 min of yours + agent time · **Claude needed:** yes, as the builder only (SP1: you write the spec and the tests)
**Why now:** the Ship lane needs boilerplate (Dockerfile, Terraform skeletons, CI YAML) that Claude may build, and under SH7 each comes from your spec with checks first. This rep practises on a learning-system tool outside the agent (GAM `tools/`, not under SH1) that you need anyway.
**📖 Read (consume):** [Ch56 §56.3–56.4](../fieldguide/spec-driven-development.html#anatomy) — read before Step 2, then close it. The `rep-log` example in §56.3 is a model; do not copy it.

## The request (as a stakeholder would say it, on purpose a little vague)
"I want something that tells me when `NEXT.md` is broken before I commit: tables whose rows don't line up, Ready reps whose file doesn't exist, reps with no reading line, a rep id used twice. It should run in the terminal and in pre-commit, and it must never change the file."

## Step 0 — Predict (5 min)
How many clarifying questions will the agent raise? Will the first build pass all your tests? Which requirement will it get wrong, and will that be its fault or the spec's?
> _Predictions:_

## Step 1 — Size it (2 min)
Using Ch56 §56.10: none · paragraph · page · kit? Why?
> _Weight and why:_

## Step 2 — Write the spec (25 min) → `GAM/tools/next_lint/SPEC.md`
Use the nine elements: intent, non-goals, requirements, scenarios, contracts, constraints, verification, decision rights, budget. Minimums:
- at least 5 requirements in EARS, each with an id (`NL-1`…), **at least one "If …, then …" (unwanted behaviour)**;
- at least 3 Given/When/Then scenarios, one of them an unhappy path;
- one **frozen contract**: the command line, exit codes and the exact output line format;
- constraints: Python 3.12, standard library only, read-only on the file, runs with `uv run`;
- "Decide alone" and "Ask first" lists, and a budget with a stop rule.
Keep it under one page. If it grows past that, you are specifying the *how*.

## Step 3 — Write the checks first (15 min) → `GAM/tools/next_lint/test_next_lint.py`
You write these, not Claude (SP2). One pytest test per scenario, using tiny `NEXT.md` samples written to `tmp_path`. Add one test that runs the tool against the real `learning/NEXT.md` and expects exit code 0 (or the findings you know about). Write down the falsifier you will use in Step 6 (which check you will break, and which test must go red).
> _Falsifier:_

## Step 4 — Clarify (5 min)
New Claude Code session in the GAM folder, **plan mode**. Prompt:
"Read tools/next_lint/SPEC.md and tools/next_lint/test_next_lint.py. Do not write code. List every ambiguity, assumption and missing case in the spec, numbered, and say which test would catch each."
Answer them **by editing the spec**, not in chat. Count them.
> _Clarifications (count, and the one that surprised you):_

## Step 5 — Build (agent time; you watch, don't steer)
"Implement tools/next_lint per SPEC.md. Do not modify SPEC.md or test_next_lint.py; if one looks wrong, stop and tell me. Stop when the tests pass, or after two failed attempts at the same test, and report."
Your check, in PowerShell: `cd "C:\Users\sujith\Documents\Claude Local\Projects\repos\genai-agent-mastery"; uv run pytest tools/next_lint -q`

## Step 6 — Verify and review (10 min)
1. Run the tests. First-pass: did the first complete build pass everything?
2. Falsifier: break the check you named in Step 3 by hand; the test must go red; restore it.
3. Run it on the real file: `uv run python tools/next_lint/next_lint.py learning/NEXT.md` (or the command your contract froze).
4. Read the diff: any file touched outside `tools/next_lint/`? Any dependency added? Any test or spec edited?
5. Add the row to `learning/spec/MEASURES.md` (weight, spec words, agent, clarifications, first-pass, fix rounds, review minutes).
> _Findings:_

## Step 7 — Defend (5 min)
- Ch56 Prove-it Q2: the five EARS patterns, and which one covers what agents leave out.
- Which requirement did the agent get wrong (or nearly)? Rewrite that requirement so it could not have been misread.
- Prediction 1 of Ch56: the tests passed; what does that prove, and what does it not?
> _Answers:_

## Done when
- [ ] `SPEC.md` ≤ 1 page, tests written before the build, falsifier went red
- [ ] Row in `learning/spec/MEASURES.md`
- [ ] Optional: add the linter to pre-commit (that is periphery too — spec it in two lines first)
- [ ] LOG line + 1–2 cards (start from Ch56's card candidates)
