# Section structure inside a portal field — calibration (loaded on demand)

Loaded by writing-style when the writer is formatting a multi-section portal field. The rule plus the H2/H3 placement boundary plus the multi-paragraph-subsections requirement stay in SKILL.md; this file holds the examples and the rationale.

## Bold-inline examples

- `**Workstream 1: Decoupled Pretraining.** ...` instead of `### Workstream 1: Decoupled Pretraining\n...`
- `**Phase 1: Mechanism validation (30M-100M).** ...` instead of `### Phase 1: Mechanism validation\n...`
- `**Scientific Gap.** ...` instead of `### Scientific Gap\n...`
- `**Best-case outcome.** ...` instead of `#### Best-case outcome\n...`
- `**R1. Capability impact risk.** ...` instead of `### R1. Capability impact risk\n...`

## Why bold-inline over markdown sub-headings

Most portal text fields (SurveyMonkey, SMApply, ARIA's submission form) do not render markdown, so `### Workstream 1` pastes in as a literal `### Workstream 1` string. Bold-inline (`**Workstream 1: ...**`) either renders as bold or passes through neutrally, both of which read cleanly. The bold-inline form also reads as continuous prose to a reviewer rather than fragmenting a 700-word Approach into eight visually-distinct sub-sections.

## Italics for nested labels

Italicise phase / sub-step labels (`*Phase 1: Mechanism validation (30M-100M parameters).*`) where they introduce a paragraph and where the bold-inline form has already been used at a higher level — this reads as a textbook plan, not a slide deck.
