# Plain-Language Summary Template (P26)

The Plain-language Summary (sometimes called Executive Summary or Project Summary) is the first thing a reviewer reads. It must deliver one specific theory of change, not a tour of capabilities.

## Failure mode

When the AI cannot synthesize a clean theory of change, the Summary turns into a list of research directions and re-uses the RFP's prompt language. James flagged exactly this:
> the LLM is struggling to find a clear idea here. It's putting together some different ideas and is re-using the prompt from the RFP to talk about steering and deception, etc. but the concrete idea that we're proposing is not being presented clearly.

The good Schmidt response is the calibration target:
> Today's alignment methods are post-hoc patches that suppress but don't remove the underlying misalignment from AI systems. They are fragile under both intentional pressure (jailbreaks, fine-tuning attacks) and ordinary use (sycophancy, persona drift over long contexts). We propose pretraining-time alignment methods that shape model behavior from the start, testing the techniques at frontier relevant scale, and open-sourcing everything to lower the barrier for entry to the field for more researchers.

Four sentences. One named mechanism. One named deliverable. No method shopping.

## Anti-pattern: symptom catalogue before claim (P32)

The opening sentence of the Summary names *one* tension, not a list of symptoms. The pipeline has produced slop openings of this shape:

> **Slop.** Language models routinely produce statements they "know" are wrong: they confabulate facts they cannot back up, they agree with users they should correct, and they perform helpfulness over honesty. Existing detection tools treat all of these as one binary signal in the model's internals, but they have different mechanisms.

Three symptoms, colon-and-list, then the claim. The reader has to hold three items in working memory before learning what the proposal addresses. Rewrite to name the tension first:

> **Good.** Existing whitebox detection methods collapse two different deception mechanisms into one statistical signal: cases where the model's internal representation already knows the right answer (sycophancy, role-play deception) and cases where it does not (confabulation). The conflation is the gap this proposal closes.

One claim, then the elaboration. The two-mechanism distinction drives every workstream as an answer to that one tension.

**Same precept applies to Problem and Key Scientific Question openings.**

## Required shape (≤ 150 words)

Deliver, **in this order**:

1. **The problem** (one or two sentences): what is broken about the current state of the world, named concretely.
2. **The proposal** (one sentence): the specific method or method-family the work introduces.
3. **Why it works** (one sentence): the mechanism, or the prior result that motivates confidence.
4. **What gets delivered** (one sentence): the concrete output of the funded work.

## Test

If the Summary lists 3+ research directions or capabilities without naming **a single mechanism**, it has failed.

If the Summary re-uses three or more proper-noun phrases from the RFP prompt without saying anything specific about *this* proposal's approach, it has failed.

If a reader cannot, after reading the Summary alone, answer "what is the one thing this team is proposing to build or test?", the Summary has failed.

## When you can't write a good Summary

This is usually a signal that the underlying theory of change is not yet clear — not a writing problem. **Stop and flag it** rather than producing a wandering Summary:

> `[NEEDS HUMAN SYNTHESIS — theory of change is not yet sharp enough for a Plain-language Summary. Draft of current best attempt below; please refine before submission.]`

The completeness reviewer surfaces this marker; James or the lead applicant resolves it before submission. This is honest about the limit of automated synthesis on a scattered brain dump.
