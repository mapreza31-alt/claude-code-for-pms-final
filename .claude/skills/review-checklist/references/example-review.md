# Example output (illustrative, invented brief)

This is a made-up brief, "Faster bulk callout confirmation", used only to show the expected shape and tone of a review.

---

# Brief review: bulk-callout-confirm.md
Reviewed 3 Oct 2026 against: bulk-callout-confirm.md, support tickets cited in the brief

## Checks

| # | Check | Status | Evidence from the brief | Gap or concern | Corrective action |
|---|---|---|---|---|---|
| 1 | Target user | PASS | "Handlers sending bulk callouts during multi-site incidents" (§1) | None | — |
| 2 | Problem definition | PARTIAL | "Handlers say confirmation takes too long" (§1) | Only 3 tickets cited; no timing data. | Add the current median time-to-full-coverage from callout data, or say it isn't available. |
| 3 | Problem-solution alignment | PARTIAL | Adds "a redesigned incident map" (§2) | The map isn't linked to slow confirmation. | Remove the map or state how it shortens confirmation. |
| 4 | Ownership and accountability | FAIL | "Owner: Dispatch team" (header) | No named person for delivery or outcome. | Name the PM accountable and an engineering lead. |
| 5 | Success measurement | PARTIAL | "Confirmation feels faster" (§3) | Not measurable; no baseline or check date. | Use median time-to-full-coverage, with baseline, target and a check 4 weeks after launch. |
| 6 | Scope consistency | PARTIAL | §1 is handlers only; §3 measures responder satisfaction | Measure doesn't match the user in scope. | Measure the handler outcome named in §1. |
| 7 | Scope exclusions | PASS | "Out of scope: SMS fallback, Supply integration" (§4) | None | — |
| 8 | Assumptions and dependencies | PARTIAL | "Assumes push reliability fix holds" (§5) | Doesn't say who confirms it or by when. | Name the engineer and the date it will be confirmed. |
| 9 | Executive readiness | PASS | One page; decision in first paragraph | None | — |

### Success-measure data check
- Baseline from existing data: Partly — callout timestamps exist, but "full coverage" isn't defined.
- Measurable from future pings: Yes — ping outcomes and timestamps are logged.
- Additional tracking needed: A stored definition of "full coverage" per callout.

## Overall readiness: Not ready to send
No named owner (FAIL on check 4) and the success measure can't be checked.

## Critical blockers (must fix before sending)
1. Name an accountable owner (check 4).
2. Replace "feels faster" with a measurable criterion with baseline and target (check 5).

## Recommended improvements (non-blocking)
- Cut or justify the incident map (check 3).
- Add the timing data behind the problem statement (check 2).

## Outstanding questions
- How should "full coverage" be defined? — engineering manager
- Is there a pre-launch baseline for confirmation time? — data analyst

Want me to make these fixes in the brief?
