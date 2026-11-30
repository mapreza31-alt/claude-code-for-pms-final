# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification (cohort ccpm-2026.1). Everything in it is a fictional
teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

I'm the new PM for **Rook Dispatch**. Priya left on 21 Aug 2026 without overlapping with me.
Sources: rook-wiki (About Rook, Glossary, Team directory, Releases, Q3 roadmap,
Product briefs) and `00-rook/company/notes/handoff-from-priya.docx`.

### Company
- Rook Industries sells coordination and provisioning software to independent masked
  responders and the handlers and quartermasters who support them. Rook employs no
  responders. Founded 2014, about 241 staff, HQ at Site Aleph, mostly remote.
- Revenue is a subscription priced per active responder.
- **Confidentiality is a hard rule:** Rook never stores or reconstructs a responder's
  legal identity, only capability tags, availability and callout history. Read Security
  Policy 4.1 before designing anything that touches responder records.
- The release train ships monthly as 4.x. Routing config ships *in the release*;
  handlers can't change it at runtime.

### Products
- **Rook Dispatch (mine):** a handler's web console plus a responder phone app. An
  incident comes in, responders are ranked by routing priority, the top one gets a
  ping, and they take it or turn it down; if they don't answer it's missed. Either way
  the callout moves to the next responder.
  Metrics: **acceptance rate** (headline, reported weekly), **time-to-accept**
  (median), **coverage gap**.
- **Rook Supply:** gear provisioning (requisitions → quartermaster approval →
  fulfillment → maintenance schedule; field failure reports). It *reads* the Responder
  Availability Record that Dispatch writes, so Dispatch changes reach Supply's
  maintenance scheduling with no change on their side.

### Vocabulary
- **Responder:** takes callouts; not an employee. **Handler:** looks after a responder
  and is the main console user. **Quartermaster:** owns stock and approvals (Supply).
- **Cover identity:** the public persona. Rook holds no link from it to a legal identity.
- **Callout:** a request to attend an incident. **Ping:** one callout offered to one
  responder. Its outcome is **taken**, **turned down** or **missed** (the ping wait ran
  out). Missed and turned down are counted separately.
- **Ping wait:** time before a ping counts as missed. The same for everyone, set per
  release.
- **Routing priority:** the ranking score. Inputs are proximity (travel-time estimate),
  availability, capability match and recent acceptance history. Turning down or missing
  a ping lowers your future rank.
- **Capability tags:** flight, structural-entry, hazmat-tolerant, cold-weather, aquatic,
  crowd-management, de-escalation.
- **Mutual aid**, also called "shared cover between responders": not supported yet;
  being explored for Q4.

### People (Dispatch team, as of 2 Sep 2026)
On the wiki, comments are signed with roles. This is who each role is:
| Role in comments | Person | Notes |
|---|---|---|
| Engineering manager | **Marcus Oyelaran** (Site Aleph) | Runs Dispatch eng. Priya: "start here." Can pull rough numbers. |
| Staff engineer | **Wen Li** (Berlin) | Built the ranking logic. Nothing about it is written down, so ask her. Prefers DMs. |
| Product designer | **Sofia Marino** (Site Aleph) | Console and phone app; ran the September interviews. |
| Support lead | **Nadia Hoffmann** (Berlin) | Owns tickets; hears from handlers first. Priya suggests a standing 15 min. |
| Director of Product | **Helen Achebe** (Site Aleph) | My director; owns roadmap and commitments. |
| Data analyst | **Ravi Menon** (Singapore) | Owns the official weekly acceptance numbers. Not in the 4.2 thread or the handoff. |
| (former PM) | Priya Raghunathan | Left 21 Aug. Marcus has her number. |

### Releases
- **4.0** (7 Apr): new console navigation, profile redesign, routing override audit log.
- **4.1** (16 Jun): proximity now uses a travel-time estimate, bulk callout, push reliability.
- **4.2** (12 Aug): proximity weighted up relative to recent acceptance history;
  **ping wait cut from 90 to 60 seconds**; console filters persist; three defect fixes.

### Where things stand on 4.2 (facts only; there's no agreed explanation yet)
- Since 4.2, fewer pings are being taken and handler complaints are up. On 18 Aug
  callout tickets were running at about 3× normal. By 26 Aug the split was about ⅔
  "my phone never goes off" and ⅓ "it was gone before I could answer." Nadia linked
  the second theme to the 60-second ping wait and said she couldn't explain the first.
  A handler emailed support directly, which is unusual.
- On 14 Aug Marcus asked whether the 4.2 ranking change was *meant* to apply to
  responders who have been turning jobs down. The config doesn't seem to tell them
  apart. **Nobody has answered.** Wen said she'd look once she was back on 24 Aug.
- Priya's view: the drop is mostly the usual August dip and should recover in
  September. Don't make this a conversation about reverting 4.2; the ranking change
  was asked for by responders covering wide areas. Nobody has pulled real numbers to
  check this. Marcus offered only rough ones, and Ravi's weekly report wasn't cited.
- On 28 Aug Marcus planned to "regroup properly on the 4.2 picture" about a week after
  the new PM started. I haven't found any record that it happened.

### Roadmap (Q3; last reviewed 30 Jun, so stale; every item still lists Priya as owner)
- 4.2 commitments: the ranking change and ping timeout tuning **shipped**.
  **Availability Confidence** (a confidence score next to a responder's stated
  availability) was committed to 4.2 but **isn't in the 4.2 release notes**.
- **Requisition approval chains** (Supply), committed for 4.3. The brief asks for a
  second approval over $2,000 but then piles on scope: a 48-hour reroute, a cross-site
  dashboard, handler visibility and replacing Halloran's spreadsheet. Phasing is TBD.
- Exploring for Q4: **Handler phone app** (brief from 8 Sep; Sofia is exploring it but
  it isn't staffed; scope is notifications, status view and one-tap contact) and
  **Shared cover** (mutual aid).
- Other briefs: **Bulk callout** (shipped in 4.1; its brief said to get a baseline for
  time-to-full-coverage first). **Routing override audit log** (shipped in 4.0).

### My open to-dos from the handoff
1. Agree with Helen which items squeezed out of 4.2 are still Q3 commitments
   (Priya says this conversation never happened).
2. Write down how Dispatch decides who gets pinged. There's no doc; Wen is the source.
3. Expect tickets about filter persistence. Priya calls them cosmetic noise.
4. Re-assign owners on the roadmap. Every item still says Priya.

- The rook-database has 5 tables (pings, callouts, support tickets, responders, handlers) covering 29 Jun–7 Sep 2026; the Research page holds only the 4 Sept interviews (Aunt Dot, Mr. Ambrose, Halloran, Kip).
- Weekly acceptance was 75–78% before release, 54% in the release week, then 66%, 67%, 73%. Misses jumped on 12 Aug and the week of 3 Aug was the best on record, which contradicts Priya's "August is always soft". With no data before 29 Jun, past years can't be checked.
- The data stores missed and turned down separately, but the code (`history.py`) penalizes both the same way. Recent-acceptance scores aren't in the database.
- The responders pinged least after 4.2 were Farlight, Meteor Mite, The Undertow and Vesper. Their handlers filed no tickets, so their drop shows only in the data and the interviews.
- Contradictions to raise: cover names are stored in the `responders` table, against "never stored"; the approval-chains brief clashes with Halloran's complaint about approval speed; the phone app brief goes beyond what Aunt Dot asked for; two tickets say maintenance was booked on a bad day.
- Still open: Availability Confidence (no trace anywhere), Ravi's weekly report, and time-to-accept and coverage gap, which can't be computed from the database.
- Support tickets (147, 29 Jun–7 Sep): phones gone quiet 30, Supply/gear 26, callout gone before the responder could answer 16, saved filters 16 (12 problems, 2 old requests, 2 thank-yous), then smaller console, profile, sign-in and other groups. Many tickets are near-identical pairs with a different responder's name.
- Correction to the line above about least-pinged responders: Farlight and The Undertow have many quiet-phone tickets (e.g. 3060, 3081, 3121). No ticket mentions Vesper, Meteor Mite, The Gale or Sgt. Bulwark.
- All but one vanished-callout ticket were filed on or after 12 Aug. Ticket 3043 (Captain Vantage, "coat and one boot on") is the same story Mr. Ambrose told in his interview.
- Only in interviews: wanting the handler told when a callout is live (Dot, Ambrose), and one responder overloaded (The Gale) while another is idle (Meteor Mite). No ticket complains of too many pings.
- Only in tickets: 17 layout and navigation, 11 profile and availability settings and 6 sign-in complaints, plus filter problems across two computers or a shared one. Interviewees called the layout fine.
- Interviews vs tickets on maintenance: Halloran says scheduling got smarter; tickets 3054, 3109, 3057 and 3126 say servicing landed on marathon day and reminders came late.
- Confirmed in rook.pings: misses went from 2.3% to 18.0% of pings after 4.2, and the gap before the next ping after a miss went from about 92 s to about 62 s. Unfilled callouts went from 5.5% to 11.1%, and pings per callout from 1.23 to 1.39.
- Routing code (00-rook/code/dispatch-routing): a miss costs −0.12, the same as a turn-down, and a take earns +0.08. Scores never recover over time. 4.2 changed the weights to proximity 0.60 and acceptance 0.25. Availability is the only step that removes anyone; console filters don't affect pings.
- Working explanation, not yet confirmed by Wen: early misses pushed Vesper, Farlight, The Undertow and Meteor Mite down the ranking, and with no pings they couldn't recover. Their work moved to The Gale, Nightwell and Stormwrack. The Undertow went from first on most Harborside callouts to 1 of 10–11 a week.
- Tickets and pings agree on timing: "gone before answering" from 12 Aug, "phone quiet" from 17 Aug. They disagree on who: no tickets about Vesper or Meteor Mite, while Ashgrove and Halfmoon have many tickets but only small drops.
- Drafted a leadership brief with next steps: Wen confirms the ranking, Ravi checks the numbers, Helen decides the 4.3 fix (including resetting the scores of the four), and the PM and Nadia reach out to handlers.
- Still open: whether names can go in the brief (Security Policy 4.1), fewer callouts a day after 4.2 (20 → 17), and whether the Supply maintenance tickets are linked to the routing change.
- Module 4 code read: offer.py runs each callout, routing.py ranks, history.py keeps the score, config.py holds the settings, and availability.py also feeds Supply. In this copy, sending to the phone, finding who's free and travel time are empty placeholders; the real code's location is unknown. Nothing alerts anyone when a callout goes unfilled.
- Only a take adds points. There's no recovery over time and no reset. Scores live in program memory, filed by cover name, so a restart may reset them (unconfirmed). Replaying scores from a start of 0, 0.5 or 1 gives identical 11 Aug scores, so the unknown pre-29 Jun history doesn't matter.
- Turn-downs fell after 4.2 (21% → 18%); the whole drop is misses. Answer for Marcus: 4.2 made the score count less, but the code can't tell a miss from a turn-down, so the shorter wait penalised people who never said no.
- Score, not travel time, pushed the four down: their share of first place on home-area callouts fell from 75–85% to 4–16% while others held steady. But from 19 Aug they miss 75% of pings even when first (others 16%), so a score reset alone won't work. The cause is unknown: slow 60–90 s answers, phones not receiving, or wrong availability.
- Misses rose at every hour, not just at night. Callouts fell 15% across 14 of 15 areas, not mainly in the four's areas.
- Drafted a DM to Wen (10 questions; Q1–2 on answer times and when the clock starts matter most), a leadership one-pager (fix the cause, then score misses separately, add a floor and reset the four in 4.3) and an interactive recovery model. The model assumes about 68 s answer times, which is unconfirmed.
- Module 5: Helen asked (05-super-speed/director-request.txt) for a rough one-pager on what handlers and responders would see, not a one-number routing fix. The final brief is 05-super-speed/brief.md (same as director-brief-lean.md). It leads with the user's view, calls the four "Responder A–D" until Helen rules on cover names (decision 4), and ends with "Questions you might have".
- Checked live against the wiki: the Glossary says a miss is "recorded separately" from a turn-down but that both lower the score, so the glossary doesn't really separate them either. 4.2 comments are signed by role only; the Team directory maps the roles to names.
- Kip's 4 Sep interview: he is handler for Meteor Mite and The Gale. He sees two cards that tell opposite stories with nothing linking them, doesn't know what to tell either responder, and his top ask is dark mode.
- prototype.html (anonymized, for Helen) and prototype-meteor-mite.html (named, internal only) come from one source. Edit prototype.html, then copy it with `const NAMED = true`. Five steps: quiet week, ping, unfilled callout, three days later (miss vs turn-down), and a check of the three causes.
- Still open: the 68 s answer time in the prototype is unconfirmed (question for Wen); one-pager.html may still name responders; ticket 3043's wording was not re-read.
- Re-read the four interviews (Customer interviews database on rook-wiki, 2–5 Sep, all run by Sofia for console redesign). Counts out of 4: callout gone before answering 3 (Dot, Ambrose, Halloran; Halloran's was relayed and he said it wasn't really a complaint), handler not told a callout is live 3 (Dot, Ambrose, Kip, who wants a sound per responder), quiet weeks 2 (Dot, Kip), small text 2 (Dot, Ambrose).
- The routing problems only surfaced when handlers went off-topic; nobody was asked about them directly, so interview counts likely understate them. No responder was interviewed.
- Dot linked the quiet weeks to the vanishing callouts herself ("hadn't put those two things next to each other"). Ambrose says a slower answer used to still win the job. Neither gave timings.
- Split by persona: responders' problems trace to routing (60 s wait, misses lower rank); handlers' problems are mostly console gaps (no handler alert, no reason shown for uneven workloads, small text, dark mode). The one 4.2-related handler issue is saved filters resetting (Ambrose, twice).
- Drafted a 10-item priority backlog: investigations first (vanishing callouts, quiet weeks, answer Marcus's 14 Aug question), then handler alert, filter-reset bug, bigger text, per-responder sound, dark mode, tag legend, coverage clicks. Halloran's Supply items go to the Supply owner.
- The session's inline visuals name responders (Vesper, Meteor Mite, The Gale, Captain Vantage); anonymize to "Responder A–D" before sharing. Dot's transcript gives her full legal name, so check Security Policy 4.1 before quoting her by name.
- Module 3 re-run (rook.pings, split 12–18 Aug vs 19 Aug on): the four (Vesper, Farlight, The Undertow, Meteor Mite) missed 3% before, 50% in release week and 75% after, falling from ~49 to ~7 pings a week between them; the other 12 went 2% → 16% → 13%. Turn-downs stayed flat for everyone.
- Score arithmetic from history.py: from the 1.0 cap, 9 misses hit the 0 floor and 13 takes in a row are needed to climb back. A full 0.25 rank loss is about 19 extra minutes of travel time.
- Options weighed: a floor of 0.4 caps the loss at ~11 minutes; drifting back to 0.5 at 0.02/day takes ~25 days from 0. Neither works until the four's 75% miss rate is explained. Suggested order: find the cause (Wen), score misses apart from turn-downs, then add floor or recovery and reset the four (Helen decides).
- Made an inline before/after ping diagram (90 s vs 60 s wait, healthy vs stuck loop). It assumes a ~70 s answer time and names no responders.
- Totals vs rows: the acceptance average (77% → 54% → 73%) looks like a recovery, but the per-responder and per-day rows show the jump on 12 Aug exactly, misses coming before the pings fell, and four people still shut out while their work moved to others. Ask for totals first, then a breakdown by person and by day.
- Counts can hide rates: unfilled callouts barely moved as a count (48 → 49) but doubled as a share, and callouts needing 3+ pings went from 12 to 26 in a period 40% shorter.
- When The Undertow was pinged after 4.2 he was usually still asked first; what fell was how often he got pinged at all on Harborside callouts.
- Module 4 re-run: the course folder's only code is 00-rook/code/dispatch-routing. Nothing in the folder creates callouts or hands them to it, and the real code for sending to the phone, finding who's free and travel time isn't anywhere in the folder.
- The wiki doesn't say where that code lives either. The Rook Dispatch page adds one detail: incidents come in from a handler typing them into the console or "pushed from an intake system", which isn't named anywhere else. Wen's and Marcus's Team directory pages are blank apart from role.
- Question for Wen (Marcus as backup): where do the intake system, availability lookup, travel-time estimate and phone push live?
- The rook-database list gives row counts for callouts (~1,319), pings (~1,696) and support_tickets (~147) but not for responders or handlers.
- Module 5 re-run: brief.md is now a new one-pager (identical to one-page-brief.md) in three parts: who it's for, what changes, what it leaves out. The first must-haves are Wen finding why A–D miss and telling real misses from quiet turn-downs; if the cause isn't found, the reset slips past 4.3.
- Success measure in the brief: the four are again pinged first on home-area callouts at their own pre-4.2 rate (75–85%, now 4–16%) and stay there. Week one after a reset proves nothing; availability isn't in the database, and "home area" has no stored definition.
- Checked in rook.pings: turn-downs always come within 40 s (median ~22 s), before and after 4.2, so late answers were probably takes. The other 12 miss 13% at 60 s (falling weekly 15.7 → 11.1%), so 2–3% isn't realistic without the 90 s wait. The brief now targets "A–D no worse than the other 12".
- Engineering blockers still open: where the phone-push and availability code lives, scoring numbers, whether scores survive a restart, what Kip's card shows when rank changes per callout, a definition of "unfilled" and who gets alerted, and Security Policy 4.1 sign-off.
- prototype.html is now the hero-themed hi-fi five-scene version (same as prototype-responder-hifi.html; the low-fi copy is prototype-responder.html). The old version is in git e27fe9c, and prototype-meteor-mite.html no longer matches it. Simulated finding: once the cause is fixed, floor and recovery give the same result; they only differ if it isn't.
- Module 6: .claude/skills/review-checklist/SKILL.md now runs 9 checks (PASS/PARTIAL/FAIL), with an example in references/. Second review of brief.md: Needs revision, one blocker left: the fallback says floor/recovery "don't depend on why A–D miss", but a floor keeps A–D in rotation while still missing ~75%. Reviews are saved as 05-super-speed/brief-review.md and 06-sidekicks/briefs/routing-override-audit-log-review.md.
- brief.md now has an Owner column (Wen named on the two investigations; the rest "proposed"; Wen is on 5 of 7 must-haves), Maria accountable and Ravi measuring, a three-way fallback, and a primary measure: A–D miss no more often than the other 12 (75% vs ~11–13%), checked in weeks 2–5 after 4.3. "Home area" is proposed as where a responder got most pings, 29 Jun–11 Aug; Marcus to confirm.
- The Routing Override Audit Log brief (wiki, 5 Mar 2026; shipped in 4.0) is copied to 06-sidekicks/briefs/routing-override-audit-log.txt. Not ready to send: no success measure and no named accountable owner. Two runs of the skill graded checks 3 and 7 and the Security Policy 4.1 blocker differently.
- Scheduled task monday-review (Mondays ~8:07am, Auto mode) reviews briefs in 06-sidekicks/briefs, skipping files ending in -review.md, and overwrites 06-sidekicks/monday-run.md.
- Housekeeping done: one-page-brief.md matches brief.md again; prototype-meteor-mite.html has an "archived, internal only" banner; one-pager.html now uses A–D, "other responders", and handlers' first names only.
- The final leadership deck is 06-sidekicks/final-presentation.html: self-contained, with 12 SCR slides, an appendix and the hi-fi prototype built in. The prototype still shows "a miss doesn't count like a no" without conditions and uses a "six weeks" window, which the deck flags. The deck was not published.
