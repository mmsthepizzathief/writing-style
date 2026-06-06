# Coined Nouns — slop → plain substitutions, Tell test, coining discipline (loaded on demand)

Loaded by writing-style when the writer is uncertain whether a noun is genuine field terminology or decoration. The 3-category rule stays in SKILL.md; this file holds the slop calibration table, the Tell test, and the coining discipline for genuinely-new concepts.

## Slop → plain substitution table

| Coined / vague noun (slop) | Plain replacement |
|---|---|
| "Three threads sit on a single shared **primitive** (a SelfIE adapter)." | "All three threads use the same SelfIE adapter." |
| "**substrate**-persona miscalibration" | name the actual mechanism, e.g. "base-model versus persona representation drift" |
| "the **say-vs-represent gap**" | spell out the gap, e.g. "the gap between what the model outputs and what its internal activations encode" |
| "tracked as a **primitive** rather than a feature" | "tracked as a building block rather than an emergent feature" |
| "the **substrate** the persona runs on" | "the base model the persona runs on" |

Pattern: the coined noun is doing decorative work — it sounds technical but does not add information the plain English form would not carry. Substitute and the meaning is preserved; if not, the noun is doing genuine work and you're in Category 3 (define-and-reuse).

## Tell test

The noun's only job is to make the sentence sound more technical. Substitute the plain word; if the sentence still says exactly what you meant, the plain word wins.

## When you do coin a term (Category 3)

The first mention defines the concept in one sentence ("a property we call **weight identity**: the adapter shares its weights with the base model"), and every subsequent mention uses the same coined name unchanged. Don't drift across "the property we call X" → "the X mechanism" → "X-based architecture" within a single draft.
