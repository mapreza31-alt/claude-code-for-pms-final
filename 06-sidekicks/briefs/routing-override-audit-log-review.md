# Brief review: Routing Override Audit Log (rook-wiki)
Reviewed 29 Nov 2026 against: the rook-wiki page "Routing Override Audit Log" (one-pager, Product, Dispatch, 5 Mar 2026; the page has no comments) and the project's Working context.

*There's no local copy of this brief; it lives only on the wiki. It was written before the feature shipped in 4.0 (7 Apr 2026), so this review checks the brief as it was written, not the shipped feature.*

## Checks

| # | Check | Status | Evidence from the brief | Gap or concern | Corrective action |
|---|---|---|---|---|---|
| 1 | Target user | PARTIAL | "The support lead's team has hit this more than once" (Problem) | It never says who the log is for. It might be Support looking into complaints, or handlers, or the passed-over responder. The workflow (handling a complaint) is only implied. | Add a "Who it's for" line naming the main user and what they do with the log. |
| 2 | Problem definition | PARTIAL | "No who, no when, no why" (Problem) | The problem is clear, but the only evidence is "more than once". There's no count of complaints, and no estimate of how often handlers override. | Ask Nadia how many tickets in the last quarter needed override history, and add the number. |
| 3 | Problem-solution alignment | PARTIAL | "a short reason if they typed one" (Proposal) | The problem includes not knowing *why*, but the reason is optional. So the log may still not answer "why". | State whether a reason is required or optional, and say so if "why" will stay partly unanswered. |
| 4 | Ownership and accountability | PARTIAL | "The engineering manager's team builds it" (Owner) | A team is named, not a person. Nobody is accountable for the outcome, and no PM is named. | Name the PM accountable (Priya at the time) and Marcus as engineering lead. |
| 5 | Success measurement | **FAIL** | None | There's no success criterion, baseline, target or check date. | Add one measure, e.g. the share of "passed over" complaints Support can resolve with override history, checked 4 weeks after launch. |
| 6 | Scope consistency | PARTIAL | "Overrides only. Not a general audit log" (Scope) | Problem, proposal and scope agree. But there's no success measure to check them against, and "why" is in the problem but optional in the proposal. | Fixed by the changes for checks 3 and 5. |
| 7 | Scope exclusions | PARTIAL | "Not a general audit log for every action" (Scope) | It lists one exclusion. There are no nice-to-haves and nothing marked as deferred. | List anything considered and left out, or say "none considered". |
| 8 | Assumptions and dependencies | **PARTIAL (blocker)** | "once profile redesign wraps"; "Small, contained, ready to build" (Next steps) | "Small" is asserted, not sized. Open questions on what's already there: who can see the log, and how long it's kept. Not surfaced: the log is a new record about a responder (who was passed over, and a free-text reason), and the Working context says Security Policy 4.1 must be read before designing anything that touches responder records. | Add a Gaps section covering the sizing, who can see the log, how long it's kept, and a Security Policy 4.1 check. |
| 9 | Executive readiness | PARTIAL | Five short sections, plain language | It's concise and easy to read, but it never says what it's asking the director to decide or approve. | Add a one-line ask, e.g. "Approve for the slot after profile redesign." |

### Success-measure data check
- **Baseline from existing data:** No. Overrides aren't recorded today, which is the problem itself. A baseline of complaints is possible only if support tickets about being passed over can be picked out.
- **Measurable from future pings:** Partly. The new log would count overrides, but it's unknown whether ping records show that a ping came from an override rather than the ranking.
- **Additional tracking needed:** The override log itself, plus a support-ticket tag for "passed over" complaints and whether each was resolved.

## Overall readiness: Not ready to send
It has no success measure (a FAIL on check 5) and no one accountable for the outcome. As a record of an idea the brief is clear, but a director couldn't judge afterwards whether it worked.

## Critical blockers (must fix before sending)
1. **Add a success measure (check 5).** It needs a baseline, a target and a check window.
2. **Name an accountable owner (check 4).** One person, not "the engineering manager's team".
3. **Security Policy 4.1 check (check 8).** The log adds a new record about responders, which falls under the confidentiality rule.

## Recommended improvements (non-blocking)
- Name the main user and their workflow (check 1).
- Put a number on the evidence (check 2).
- Decide whether the reason is required (check 3).
- List what was left out (check 7).
- Add a one-line ask (check 9).

## Outstanding questions
- How many complaints needed override history, and how often do handlers override? — Nadia Hoffmann, Marcus Oyelaran
- Is the reason field required, who can see the log, and how long is it kept? — Marcus Oyelaran, Sofia Marino
- Does the log need Security Policy 4.1 sign-off? — Helen Achebe
