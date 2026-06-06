# Bare adjectives — substitutions and fix options (loaded on demand)

Loaded by writing-style when the writer needs calibration on how a bare adjective, bare superlative (P7), or bare impact verb (P11) should be rewritten. The catch rule plus the trigger lists stay in SKILL.md; this file holds the substitution examples and the (a)/(b)/(c) fix options.

## Adjective substitution table

| Bare | Replace with |
|---|---|
| "leading AI lab" | "Anthropic" |
| "top university" | "Princeton" |
| "prestigious venue" | "ICML 2026 (spotlight)" |
| "substantial funding" | "£13.4M / 3 years" |
| "experienced team" | "160-person firm; 20-person alignment team" |
| "significant acceleration" | "1 hour direction → ~100 engineering hours/week" |
| "strong track record" | 3 named outputs with links |

Pattern: replace the adjective with a proper noun (name), a quantity (number), or a hyperlink to the artifact. If none of the three is available, cut the claim — the adjective alone is not evidence.

## Bare superlatives (P7) — fix options

Bare definite-article superlatives ("the strongest", "the most rigorous", "the best", "the leading") claim a top rank without naming the field. Fix:
(a) name the comparison source ("the highest-AUROC method on the Parrack et al. 2026 deception benchmark"),
(b) soften with "among" / "one of" while keeping the citation ("among the strongest deception detectors ([Parrack et al., 2026](url))"),
(c) cut the claim.

"The strongest X" with no benchmark attached reads as advertising copy.

## Bare impact verbs (P11) — fix options

Bare impact verbs ("advances the science", "demonstrates institutional commitment", "unlocks larger investment", "lowers the field-entry cost", "accelerates progress", "enables the field") claim impact without naming the beneficiary, the metric, or the artifact that delivers it. Fix:
(a) name the beneficiary and the mechanism ("releases the SelfIE adapter family, which other whitebox-honesty groups can build on without rebuilding the 70B activation-collection pipeline"),
(b) point at the concrete artifact / number ("the $700k AE Studio in-kind matching"),
(c) cut the claim.

The verbs are not forbidden — using them as a substitute for the anchored object they should govern is.
