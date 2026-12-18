---
name: design-delivery-review
description: A designer's pre-delivery self check for a UI and UX layer they built with AI coding in a just in time flow. Use when a designer says the work is ready to deliver, asks for a delivery review, a pre-delivery check or a self check, or asks whether a coded interface matches the product requirements, stays consistent, or misses any flow.
---

# Design delivery review

Run this review when a designer who builds the UI and UX layer directly with AI coding believes the work is deliverable and asks for a check before handing it over. The review exists because the designer knows UI and UX best, and checking the work at the designer's own gate removes the cross discipline re explaining that a downstream review would need.

The review has three steps, run in order, each with its own conclusion: verify the delivery against the product requirements, check UI and UX consistency, and check completeness across the whole user journey. After the steps and any fixes, the review closes by outputting the delivery SPEC from the three steps' results. Everything else in this file is the working discipline those steps run under.

## Working discipline

- Judge only against a baseline. A written rule from the product spec or the design system is a hard baseline, and breaking it is a violation. The majority pattern across the project is a soft baseline when no written rule exists, and differing from it is a deviation, not a violation. Where no baseline exists, never report an error; ask instead.
- Keep every rule at the level of general principles, such as consistency, reuse and completeness. Specific values, sizes and timings belong to each project's own design language and live in its spec, its design system or its majority pattern. Never import a specific value from an external rule set, such as another product's motion timings or target sizes, and never judge a delivery against one.
- Give every finding an evidence pointer, a file and line, or the demo screen and the action that shows it, so the designer can recheck any judgment in seconds.
- Materials and rules are incomplete by default, because much of the design intent lives in the designer's head. Whenever anything is unclear, missing or in dispute at any point in any step, stop and ask the designer with concrete options drawn from the current project, its code, its documents and its majority patterns, giving as many options as the question needs. Always leave an opening at the end of the question for the designer to give their own answer when none of the options fits, where one typed or spoken sentence counts and is recorded word for word. Never decide a disputed point alone.
- No step is mandatory. The designer may skip any step or any single check under the same rule: name what is skipped, record it, and carry it into the final report as skipped. Skipping never needs a special reason.
- When the designer corrects one of your judgments, accept the correction, record it with its reason, and apply it to the rest of the run.

## Step one: verify against the product requirements

- Take the upstream product's spec documents and its runnable demo as the statement of the requirements, and the designer's delivery as what is being checked against them.
- Build the requirement list from the spec and the demo, then check every item against the delivery. Where a requirement is about behaviour, run the demo and the delivery and compare what actually happens, not what the code suggests.
- Report each item as matched, mismatched, missing from the delivery, or present in the delivery but not in the requirements. A mismatch is a finding with its evidence pointer on both sides, the requirement source and the delivery location.
- Where the spec and the demo disagree with each other, or stay silent on something the delivery had to decide, do not guess which side is right. Ask with options, and record the answer as the baseline for the rest of the run.
- End the step with its own conclusion: the delivery matches the requirements, or it does not yet, with the open items named.

## Step two: check UI and UX consistency

- Build the project's own baseline first, from the delivery itself and the design system behind it: the components in use, the design tokens the project defines, and the pattern used for each recurring scenario. Judge everything in this step against that baseline and nothing else. A component here means a reusable structure that actually appears in the delivery, whether or not the project keeps a formal component library.
- Components. Flag a structure that rebuilds an existing one instead of reusing it, name the existing structure and how it covers the need, and treat reuse as the default fix. A hand built structure is acceptable only when nothing already in the delivery covers the need, and that reason is recorded.
- Tokens. Extract the project's design tokens, covering colour, spacing, radius, type size, and motion values such as durations and easing, and scan the delivery for hard coded values that sit off that scale. Flag each one with the value found and the token it should have used.
- Patterns. Group each recurring scenario wherever it appears in the app, such as confirm actions, empty states or error handling, and flag the minority case that differs from the group's majority pattern.
- End the step with its own conclusion: consistent, or not yet, with violations of written rules and deviations from majority patterns listed separately.

## Step three: check completeness across the whole user journey

- Lay out the full user journey of the scoped surface, the mainline flows a user walks to complete each task, and the branch flows that leave, interrupt or rejoin them.
- Walk every flow and look for what is missing. Beyond the main success path, check that the branches a real user will hit are present and handled: failure, cancellation, going back, empty content, loading, errors, loss of connection, missing permission, and content at its extremes, such as very long text, very large lists or nothing at all.
- A missing mainline or branch flow is a finding. Where a flow is absent and it is unclear whether the absence is deliberate, ask with options instead of assuming, and record a deliberate omission with its reason so it is never raised again.
- End the step with its own conclusion: the journey is complete, or it has named gaps.

## Fixing what the steps find

- Never change code on a finding alone. For each finding the designer wants fixed, present a fix suggestion first: what changes, where, from what to what, and why, with the target value taken from the project's own baseline.
- Change code only for the fixes the designer picks, then rerun the affected step on the changed parts and confirm the finding is gone and nothing else moved.
- In the final report, describe each fixed item clearly in words as before, after and why, in plain language a designer can act on, not as parameters alone.

## Output the delivery SPEC

- After the three steps and any approved fixes are done, output the delivery's UI and UX SPEC from the three steps' results and the delivery's final state. This SPEC is the designer's delivery document for downstream, separate from the review's own report.
- Build it from what the steps established: the requirement list and its conclusions from step one, the components, design tokens and patterns from step two, and the mainline and branch flows from step three.
- Completeness is a requirement of this output, not a separate check: every item the steps inventoried must appear in the SPEC, and every entry must match the delivery's final state after fixes.
- Where the SPEC needs something the steps and the delivery cannot supply, such as the intent behind a decision, ask the designer with options under the same asking rule, and finalise the SPEC only after the designer confirms it.

## The final report

- Produce one report only, at the end of the run, after the three steps and any approved fixes are done. Do not issue a report after each step.
- Give each step its own section with its own conclusion, then one summary that keeps passed, fixed, skipped, deliberately omitted and orally supplied items in separate groups.
- Write every finding in clear words: what the problem is, where it shows, and what the delivery should do instead, each with its evidence pointer.
- Record whether the delivery SPEC was output and confirmed, or skipped.
- Save the report where the project's other delivery documents live, and name the file so the delivery and the date are recognisable.
