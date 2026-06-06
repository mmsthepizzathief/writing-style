# Over-anchoring on a single citation — remedies (loaded on demand)

Loaded by writing-style when the same citation appears to support 3+ distinct technical claims. The QSC trigger ("No single paper supports 3+ distinct technical claims") stays in `SKILL.md`; this file holds the diagnostic test and the three remedies.

## Rule

A single citation should not carry three or more distinct technical claims across the response. Bios that legitimately list an author's work do not count. When one paper is reused to justify methodology, infrastructure, throughput numbers, and a related result, the writer is leaning on it for credibility beyond what it actually shows. Reviewers notice.

## Diagnostic test

Scan the draft for the same arXiv ID, DOI, or author surname. If it appears in body prose (not bios / publication lists) supporting 3+ distinct topics, the rule fires.

## Remedies — pick one

1. **Consolidate.** Move all the references to one paragraph that does the substantive description; drop the inline cite from the other places.
2. **Diversify.** Find additional sources for the adjacent claims — the paper that established the infrastructure pattern, the paper that measured the throughput baseline, the paper that introduced the metric — so the over-anchored citation only supports the one claim it genuinely speaks to.
3. **Cut.** Drop the claims that don't actually rely on the cited paper's evidence — they were padding.

## Bio-listing exclusion

Author bios and publication lists routinely reference the same paper across multiple team members; that does not count as over-anchoring. The rule applies to body prose where the paper is invoked as evidence for a claim.
