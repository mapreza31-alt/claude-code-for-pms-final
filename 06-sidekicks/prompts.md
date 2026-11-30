# 06 · Sidekicks — prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly. You've spent five sessions on it: finding out what
went wrong, then building the fix nobody had — a working prototype,
by hand, in one sitting, for one room.

At the end of the session, type wrap up, and Claude Code saves the
prompts you wrote yourself below — not the starter prompt — updates
CLAUDE.md, and saves your work to GitHub. By Module 6 this file is a
prompt library built from your own questions.

---

### 1.

Act as an experienced Product Manager and create a reusable Claude Code skill called `review-checklist`.
Purpose
The skill should serve as a mandatory quality-control checkpoint for reviewing product briefs before they are submitted to a director or senior leadership. It should identify gaps, inconsistencies, unsupported assumptions, and missing information that could prevent informed decision-making or successful implementation.
Mandatory review checks

1. Target user: Verify that the brief explicitly identifies the intended responder, their needs, and the workflow being addressed.
2. Problem definition: Confirm that the problem is clearly articulated and supported by user research, observed behavior, or available evidence.
3. Problem-solution alignment: Verify that the proposed solution directly addresses the identified problem without introducing unrelated functionality.
4. Ownership and accountability: Confirm that the brief identifies who is responsible for moving the solution forward and who is accountable for its outcome.
5. Success measurement: Verify that the brief includes a specific, measurable post-launch success criterion. Check whether existing data can establish a baseline, whether future pings can measure improvement, and whether additional tracking is required.
6. Scope consistency: Compare the problem statement, proposed solution, requirements, and success measure to ensure the scope remains consistent throughout the brief. Flag contradictions, scope creep, or functionality introduced without justification.
7. Scope exclusions: Confirm that nice-to-haves, deferred enhancements, and out-of-scope features are explicitly identified.
8. Assumptions and dependencies: Identify unsupported assumptions, unresolved engineering questions, missing requirements, and critical dependencies that could affect implementation.
9. Executive readiness: Confirm that the brief is concise, logically structured, free of unnecessary technical jargon, and appropriate for a director-level audience.

Reporting requirements
For each check, report:

* Check name
* Status: PASS, PARTIAL, or FAIL
* Evidence from the brief supporting the assessment
* Identified gap or concern
* Recommended corrective action, if applicable

After completing the review, provide:

* Overall readiness: Ready to send, needs revision, or not ready to send.
* Critical blockers: Issues that must be resolved before submission.
* Recommended improvements: Non-blocking opportunities to strengthen the brief.
* Outstanding questions: Information that requires further research or stakeholder clarification.

Operating rules

* Evaluate the brief against the available evidence rather than making assumptions.
* Never mark a check as PASS when supporting information is missing.
* Distinguish critical blockers from minor improvements.
* Do not expand the product scope or introduce new features.
* Do not automatically rewrite the brief unless requested.
* Keep the review concise, specific, and actionable.
* Do not classify a brief as ready to send if any mandatory check has unresolved material gaps.

Create the necessary `SKILL.md` file and folder structure so the `review-checklist` skill can be reused across future product briefs. Include instructions for invoking the skill and an example of its expected review output.
Once created, test the skill against my Module 5 director's brief and report the results.

### 2.

Run review-checklist on 05-super-speed/brief.md and on 06-sidekicks/briefs/routing-override-audit-log.txt.

### 3.

Save the skill as .claude/skills/review-checklist/SKILL.md

### 4.

Set up a scheduled task named monday-review. Every Monday at 8am, run review-checklist on the briefs in 06-sidekicks/briefs and save the report to 06-sidekicks/monday-run.md.

### 5.

Show me the report in 06-sidekicks/monday-run.md.

### 6.

Show me the report in 06-sidekicks/monday-run.md.

### 7.

Show me the report in 06-sidekicks/monday-run.md.

### 8.

Read CLAUDE.md, the prompts.md file in each module folder, and 05-super-speed/brief.md.

### 9.

Review our work across each module and summarize the key findings, insights, decisions, and deliverables. Highlight how each module informed the next and flag any unresolved questions or assumptions. Keep the summary concise and grounded in our previous work.

### 10.

how can the first bullet point under housekeeping be fixed

### 11.

Act as a senior MBB management consultant and create an executive-ready, interactive HTML presentation that turns our work across all modules into a concise, recommendation-led narrative for senior leadership.
Top-down storyline
Apply the Pyramid Principle and Situation–Complication–Resolution (SCR) framework. Lead with the answer, establish why it matters, substantiate the recommendation, and close with a decision.
Structure the presentation around six core sections:

1. Lead with the recommendation: What should leadership do, why does it matter, and what decision is needed?
2. Establish the case for change: Who is affected, what problem are they experiencing, and why does it warrant action?
3. Present the evidence: What did the research reveal, and how do those findings justify the recommended solution?
4. Demonstrate the solution: What changes for the responder? Embed the high-fidelity, superhero-themed interactive prototype to demonstrate the future-state experience.
5. Define value and scope: How will we measure success, what are we intentionally excluding, and why?
6. Move toward execution: Who owns the solution, what dependencies or risks remain, and what are the recommended next steps?

MBB storytelling and design standards

* Use assertion-based slide titles that communicate conclusions, not topics.
* Ensure the slide titles alone tell a complete, logical story.
* Organize supporting arguments using MECE principles where appropriate.
* Limit each slide to one central message supported by relevant evidence.
* Translate research findings into actionable business implications.
* Prioritize the recommendation and its supporting evidence over a chronological recap of the modules.
* Distinguish validated findings from assumptions and anticipated outcomes.
* Eliminate redundant content and move supporting details to an appendix.
* Use purposeful visualizations, clear information hierarchy, and intentional whitespace.

Creative direction
Take creative freedom with the visual design while maintaining the sophistication of an MBB consulting presentation. Incorporate superhero-inspired elements into the prototype demonstration without compromising executive professionalism.
Final deliverable
Provide a self-contained, interactive HTML presentation with intuitive slide navigation, full-screen functionality, and an embedded, fully clickable prototype.
Before finalizing, challenge every slide against three questions:

* Does this slide advance the recommendation?
* Is its conclusion supported by evidence?
* Does leadership need this information to make a decision?

Remove or consolidate any slide that does not meet these criteria. Do not invent data or unsupported findings.

### 12.

Save the presentation as final-presentation.html

### 13.

show me the original one

### 14.

delete the original and keep final-presentation.html
