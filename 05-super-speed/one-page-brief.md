# Quiet responders: what we'd build instead of the one-number fix

**To:** Helen Achebe · **From:** Maria Apreza, Dispatch PM (owner) · **Status:** rough draft
*Responders are called A–D until you rule on whether cover names can appear in briefs (Security Policy 4.1).*

---

## 1. Who it is for

**Primary: a responder who has gone quiet without turning down more work.** Four responders (A–D) went from about 49 pings a week between them to about 7 after 4.2. Their turn-down rate didn't change. What changed was misses: 3% before 4.2, 50% in the release week, 75% since 19 Aug. The other 12 responders went from 2% to 13%.

- **Their problem:** 4.2 cut the ping wait from 90 to 60 seconds. The code scores a miss exactly like a turn-down and never lets the score recover. Nine misses take someone from the top score to zero, and it takes 13 takes in a row to climb back. But a responder who isn't pinged can't take anything, so they're stuck.
- **What they need:** to know a miss isn't held against them like a no, and a real way back into rotation.

**Secondary: their handler (e.g. Kip).** Kip handles Responder D and a responder who is overloaded. He sees two cards that tell opposite stories with nothing linking them, and he doesn't know what to tell either one.

## 2. What changes for them

**Must-have (4.3 package).** Every screen states only what is true at the time it ships. Owners marked *proposed* are still to be confirmed with them.

| Change | Owner | What the person notices |
|---|---|---|
| **First:** find out why A–D miss 75% even when first in line. | **Wen Li** (backup: Marcus Oyelaran) | Nothing on screen yet, but this decides whether the reset below will hold. |
| **Also first:** a way to tell a ping that never reached or wasn't seen by the responder from one they saw and let run out (a quiet turn-down). | **Wen Li** | Nothing on screen. We have no evidence yet that A–D's misses aren't quiet turn-downs. Without this, a lighter miss penalty could reward ignoring pings. |
| Score a miss separately from a turn-down. The miss penalty is set only once the step above shows how many misses are quiet turn-downs. | Wen Li *(proposed)* | If the diagnostic shows most misses are not quiet turn-downs, the responder's app says: "That one went to someone else. A miss doesn't count like a no." If it shows they are, the app just says the callout went to someone else, and no promise is made about the score. |
| A way back: a score floor or a gradual recovery *(your call)* | Wen Li *(proposed)* | Nobody drops off the order for good. A floor of 0.4 limits the worst-case rank loss to about 11 minutes of travel time, down from about 19. |
| The handler's card shows why a responder is low | Sofia Marino (design), Marcus Oyelaran (build) *(proposed)* | "Missed 3 of the last 5 pings, so lower in the order for Harborside." Kip can explain both cards. |
| An alert when a callout goes unfilled | Marcus Oyelaran (build), Nadia Hoffmann (who gets it) *(proposed)* | Today nothing tells anyone. Handlers and Support find out before a ticket comes in. |
| A one-time reset for A–D, **only after we know why they miss** | Wen Li *(proposed)*, go-ahead from you | They get pings again. Without the cause, they miss 75% even when first in line and will drop straight back down. |

**Accountable for the outcome:** Maria Apreza (Dispatch PM). Ravi Menon measures it.

**If the diagnostic isn't done in time for 4.3:**
- **Still ships:** the floor or recovery, the handler card, and the unfilled-callout alert. None of them depend on why A–D miss.
- **Ships in a limited form:** misses are recorded separately from turn-downs and shown on the handler card, but they keep the same penalty as a turn-down until the diagnostic sets a new one. The app doesn't say "a miss doesn't count like a no".
- **Moves to a later release:** the new miss penalty, the A–D reset, and the success measure below, which can't be met without them.

**Nice-to-have (only if 4.3 has room):** a "Tap if you got this" check for responders who keep missing when first in line. It won't affect their score, and it would show us whether pings are reaching their phones.

**Success measure (primary):** A–D miss no more often than the other 12 responders, measured from the ping data. Today A–D miss 75% of pings and the other 12 miss about 11–13%. Getting back to the pre-4.2 2–3% would mean revisiting the 60-second wait, which this brief leaves out.

**When we check:** weeks 2–5 after 4.3 ships. Week one after a reset proves nothing, because everyone starts from a fresh score. Ravi checks the numbers against his weekly report.

**Supporting signals** (direction, not pass/fail):
- A–D are pinged first again on more of their home-area callouts: 75–85% before 4.2, 4–16% now. Because A–D are expected to miss about as often as everyone else (~13%, not 2–3%), we expect a clear recovery but not necessarily a full return. *Home area* (proposed): the area where a responder got most of their pings from 29 Jun to 11 Aug. Marcus to confirm.
- Unfilled callouts back toward 5.5% (11.1% now).
- Fewer "my phone never goes off" tickets, counted by Nadia's tag.

Ravi will confirm the exact targets before 4.3 scope is locked.

## 3. What it leaves out

- **Reverting the 60-second wait or the 4.2 ranking change.** Responders covering wide areas asked for it. Reverting would just upset a different group.
- **The one-number change on its own.** It puts A–D back on the list but doesn't explain why they miss, and nobody would see that anything happened.
- **Telling handlers when a callout is live** (Dot, Ambrose). This is a real need, but it fits the Handler phone app Sofia is exploring.
- **Console polish:** dark mode, bigger text, a sound per responder, a tag legend. These came up in interviews but aren't about routing.
- **The saved-filter reset bug.** It's a separate fix with its own tickets.
- **Supply maintenance tickets and Availability Confidence.** There's no evidence they're linked to this, so they're tracked separately.

## Gaps I can't fill yet

- **Why A–D miss 75% even when first in line.** It could be slow answers, pings not reaching the phone, or wrong availability. This is now the first must-have (owner: Wen).
- **Whether misses are really "not a no."** There's no evidence either way yet. This is now a must-have (owner: Wen).
- **No responder has been interviewed.** The responder's view here comes from data and from what handlers relayed.
- **Our numbers come from the ping data** and haven't been checked against Ravi's weekly report. Time-to-accept and coverage gap can't be measured from our data.
- **The size and date of 4.3** are unknown until Marcus sizes the package.

**Decisions for you:** (1) ship the package in 4.3, not the one-number change today; (2) a floor or a gradual recovery; (3) whether cover names can appear in briefs.

*Click-through: [prototype-responder-hifi.html](prototype-responder-hifi.html). It shows A's phone today next to A's phone after the fix, in five scenes. Its callouts, timings and ranking model are simulated, and scene 5 lists every assumption.*
