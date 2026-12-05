# R37 · ARB L1 — explain the reference build in 2 minutes and handle the traps

**Lane:** catch-up sprint, ARB rung **L1** (L-32) · **Repo:** aicoe-reference-build (ARB), read-only · **Time:** 3 sittings × 45 m + a 45 m exam · **Claude needed:** only for the exam (`prompts/REP_SESSION.md`)
**Why now:** GTM got the build on 3 Dec and you are its claims authority (D80 item 3D). L1 is the floor: say what it is in 2 minutes and never cross a "don't say" line when a seller or a client pushes.
**📖 Read (consume):** ARB handbook v1, part "Understand" 1–6 (PDF: `Governance Local\build-handbooks\aicoe-reference-build\exports\aicoe-reference-build-handbook-v1.pdf`, or the published copy). The handbook is at `gr1`, the drill at `gr1.1`: where they differ, `docs/showcase/CLAIMS_CARD.md` wins. Then field guide Ch54 §54.2, §54.4–54.9 (Defending your builds).
**Rule:** the drill is a study aid, not a quotable source. Only the claims card is quotable (ARB `AGENTS.md` §4).

**Open the drill** (it lives on a branch; nothing to check out). One line in PowerShell:
`cd "C:\Users\sujith\Documents\Claude Local\Projects\Governance Local\aicoe-reference-build"; [Console]::OutputEncoding = [Text.Encoding]::UTF8; git show claude/gtm-qa-drill:docs/review/GTM_QA_DRILL.md | Set-Content -Encoding utf8 "$env:TEMP\GTM_QA_DRILL.md"; git show claude/gtm-qa-drill:docs/review/GTM_QA_DRILL_cards.md | Set-Content -Encoding utf8 "$env:TEMP\GTM_QA_DRILL_cards.md"; code "$env:TEMP\GTM_QA_DRILL.md" "$env:TEMP\GTM_QA_DRILL_cards.md"`
(The first part makes PowerShell read git's output as UTF-8, so the arrows and dots survive. The copies sit in your temp folder, outside every repo.)

## Step 0 — Predict (5 min, before opening anything)
1. Write your own 2-minute explanation of the build as 5 bullets.
2. Name the 3 questions you most fear from GTM or a client, and what you'd say today.
3. Which of GTM's six presentation sections do you think is "not built" at all?
> _Predictions:_

## Sitting 1 (45 min) — read, then drill A1–A15
Read handbook "Understand" 1–6 (skip what you know). Then drill Part A sections 1–3 (A1–A15) aloud: cover the answer, say yours, check it against **the answer and the "Don't say" line**. Mark each: ✓ right · ~ right but crossed a line or missed the status · ✗ wrong.

| Q | Mark | What I missed |
|---|---|---|
| A1–A15 | | |

## Sitting 2 (45 min) — drill A16–A35
Sections 4–6, setup, Gemini Enterprise, licence, cost. Same marks.

| Q | Mark | What I missed |
|---|---|---|
| A16–A35 | | |

## Sitting 3 (45 min) — the traps and your 2 minutes
1. Part B, traps B1–B10, cold. Mark them.
2. Part C: read the 2-minute script once, then close it and write **your own** version (about 300 words). Every capability sentence must be a claims-card line; say which row.
3. Record yourself saying it on your phone, 2:00 max. Listen once: any "don't say" phrase? Fix and re-record.
4. Re-drill every ✗ from sittings 1–2.

| Trap | Mark | The line I must not cross |
|---|---|---|
| B1–B10 | | |

> _My 2-minute version (with card rows):_

## Exam (45 min) — new chat in the Governance project, paste `prompts/REP_SESSION.md`, "Today's rep: R37"
The coach plays a GTM seller. You give your 2-minute text (or read the recording's transcript). It then asks the 10 traps in random order and 15 random Part A questions, and asks why the drill's "Where the docs disagree" table says the card wins over `SELF_TEST.md` answer 7.
**Pass test (rung L1):** no "don't say" phrase in your 2 minutes · traps 9/10 · Part A 13/15 with the right status (built / partial / not built / Phase 2) and no line crossed · graded ≥ B.
> _Exam notes:_

## Done when
- [ ] Pass test met; the coach sets ARB **L1** to ✅ in `maps/comprehension_map.md` §0
- [ ] LOG line; up to 5 cards in `cards/REVIEW.md`, only for points you defended (R4), starting with the traps you missed first time
- [ ] Commit: `cd "C:\Users\sujith\Documents\Claude Local\Projects\repos\genai-agent-mastery"; git add learning; git commit -m "rep: R37 ARB L1"; git push`
