# Brief review: 05-super-speed/brief.md
Reviewed 29 Nov 2026 against: brief.md (after the first round of blocker fixes), director-request.txt, and the project's Working context.

*Second review. The first review found four blockers (fallback contradiction, uncheckable success measure, missing owners, responder copy presuming the diagnostic). All four were fixed in the brief. This file replaces that first review.*

## Checks

| # | Check | Status | Evidence from the brief | Gap or concern | Corrective action |
|---|---|---|---|---|---|
| 1 | Target user | PASS | "Primary: a responder who has gone quiet…"; "Secondary: their handler (e.g. Kip)" (§1) | None | — |
| 2 | Problem definition | PARTIAL | Miss rates 3% → 50% → 75%; ~49 → ~7 pings/week (§1) | The need ("know a miss isn't held against them") is still stated as fact. No responder was interviewed, and Gaps says there's "no evidence either way". | Say in §1 that this need is inferred from data and handler reports. |
| 3 | Problem-solution alignment | PARTIAL | App copy now depends on the diagnostic (§2) | Fixed. The unfilled-callout alert still isn't linked to the §1 problem. | Add one line to §1 on unfilled callouts (5.5% → 11.1%). |
| 4 | Ownership and accountability | PARTIAL | Owner column; "Accountable for the outcome: Maria Apreza" (§2) | Five owners are still *proposed*. Wen is on five of the seven rows, including the step everything waits on. | Confirm owners with Wen, Marcus, Sofia and Nadia before sending, or tell Helen they're unconfirmed. |
| 5 | Success measurement | PARTIAL | "A–D miss no more often than the other 12"; "weeks 2–5 after 4.3 ships" (§2) | One error: only A–D get reset, so not "everyone starts from a fresh score". Also, four responders over four weeks is a small sample, so the comparison could be noisy. | Correct the week-one reason, and ask Ravi what sample size he'd trust. |
| 6 | Scope consistency | PARTIAL | Fallback: "the floor or recovery… None of them depend on why A–D miss" (§2) | This claim doesn't hold. A floor keeps A–D in rotation while they still miss 75%, the very risk the brief raises about rewarding ignored pings. The fallback release also has no success measure, because "the success measure below" moves to a later release. | Rewrite the fallback line. Say the floor/recovery choice only matters if the cause isn't found, and name the signal that 4.3 is judged by in that case (e.g. unfilled callouts). |
| 7 | Scope exclusions | PASS | §3 lists six exclusions with reasons, plus a labelled nice-to-have | None | — |
| 8 | Assumptions and dependencies | PARTIAL | "Gaps I can't fill yet" (5 items) | Still not surfaced: where the phone-push, availability and travel-time code lives; whether scores survive a restart; what "unfilled" means. | Add these to Gaps, with Wen or Marcus as the person to answer. |
| 9 | Executive readiness | PARTIAL | Clear 3-part structure; "Decisions for you" at the end | It's longer after the fixes, the decisions are still at the bottom, and "a floor of 0.4" is still setting-level detail. | Move the decisions up under the title, and describe the floor by its effect on users. |

### Success-measure data check
- **Baseline from existing data:** Yes. Miss rates for A–D and for the other 12 come straight from the ping data.
- **Measurable from future pings:** Yes. Each ping's outcome is logged, though A–D's small numbers make weekly figures noisy.
- **Additional tracking needed:** For the primary measure, none. For the supporting signals: a confirmed home-area definition and a tag for "my phone never goes off" tickets. The diagnostic also needs a way to tell an unseen ping from an ignored one.

## Overall readiness: Needs revision
The four earlier blockers are fixed. One new one remains: the fallback plan says something the rest of the brief contradicts, and it bears on decision 2.

## Critical blockers (must fix before sending)
1. **Fallback claim about the floor or recovery (check 6).** "None of them depend on why A–D miss" isn't true for the floor or recovery. Helen's decision 2 (floor or recovery) only matters if the cause isn't found, so she needs to see that. The fallback release also needs its own success signal.

## Recommended improvements (non-blocking)
- Correct the week-one reason (check 5).
- Confirm the proposed owners, or flag them as unconfirmed to Helen (check 4).
- Move "Decisions for you" to the top and replace "0.4" with its effect (check 9).
- Say the responder's need is inferred (check 2), and link the alert to the problem (check 3).
- Add the three missing dependencies to Gaps (check 8).

## Outstanding questions
- Why do A–D miss 75%, and can we tell unseen pings from ignored ones? — Wen Li
- Where do phone push, availability and travel time live, and do scores survive a restart? — Wen Li (Marcus as backup)
- What sample size makes the four-week A–D comparison trustworthy? — Ravi Menon
- Do the proposed owners agree? — Wen, Marcus, Sofia, Nadia
