# Funder-Cap Justification Anti-Pattern (P25)

**Rule:** Body prose must not justify research decisions (scope, duration, ask amount, indirect-cost split, keyword count, milestone count) by reference to funder caps or policies. The research need drives the design; cap-fit is a side effect, never a stated reason.

## Why this matters

A human reviewer reads "12-month duration extracts the maximum funding rate" or "$10,000 below the $1M cap to satisfy Schmidt's strict ≤ 10%-of-direct indirect policy" and sees a team optimizing for the cap rather than for the work. The good frame is the inverse: state the resources the research needs, and let the request *happen* to fit the funder envelope. If a particular scope produces a request that exceeds the cap, the answer is to cut scope, not to advertise the cap-fit as a rationale.

## Slop → human rewrite

| Slop (cap-driven framing) | Human rewrite (work-driven framing) |
| --- | --- |
| "12-month project extracts the maximum funding rate and lands all four quarterly deliverables inside Year 1" | "The research plan completes within 12 months. Year-1 milestones cover [items]." |
| "$10,000 below the $1M cap to satisfy Schmidt's strict ≤ 10%-of-direct indirect policy" | "$990,000 over 12 months." (no commentary on the cap) |
| "Total ask: $X, sized to fit within the maximum funding rate" | "Total ask: $X over [duration]." |
| "Indirect cost rate set to 10% to satisfy the funder's policy" | "Indirect costs: $X (10% of direct). AIAF F&A covers ..." |
| "The Schmidt template's default formula `=G23/0.9-G23` (10% of grand total = 11.11% of direct) is overridden by entering $X directly in row 24G to satisfy the strict 10%-of-direct interpretation" | (do not override the template — work the budget so the template formula produces the right number; if the template produces something the funder explicitly disallows, escalate via the funder reviewer skill, not via body prose) |

## What stays

The funder constraints CAN appear in:
- the Budget xlsx (the canonical place for numbers and percentage splits)
- the plan markdown (`01-plan.md`) as a private note for the team
- the funder-reviewer skill instructions (compliance check)

The constraints MUST NOT appear:
- in the Plain-language Summary
- in Approach, Novelty, Feasibility, Team, Risks, Existing Funding narratives
- in the Budget Justification narrative as the *reason* for a choice

## Test

Scan body prose for: `cap|maximum funding|to satisfy.*policy|below the \$\d|to fit within.*limit|under the.*cap`. Any hit needs rewriting to research-need framing.

## Defaults that follow from this rule

- **Keyword fields default to ≤ 5 keywords**, even if the RFP allows more. Pick the 5 search terms the team would most want a reviewer to find the proposal by. Padding to the cap is the same anti-pattern in miniature.
- **Milestone counts** are driven by the work, not the funder template's row count. If the milestone template has 6 rows and the work has 4 natural milestones, leave 2 blank.
- **Duration** follows from the work. If the natural project length is 18 months and the funder's standard is 12, propose 18 with rationale tied to the deliverables — not "we chose 12 to maximize the funding rate."
