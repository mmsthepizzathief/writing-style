# Citation format — inline-link forms by claim type (loaded on demand)

Loaded by writing-style when the writer is choosing the inline-link form for a specific kind of claim. The Subsequent-mentions rule (P9 catch — first **load-bearing** mention carries the link) stays in SKILL.md; this file holds the per-claim-type format table.

| Claim type | Form |
|---|---|
| Paper / preprint | `Author et al. (Year), [arXiv:NNNN.NNNNN](url)` or `[DOI](url)` |
| Method / technique | `RLHF ([Christiano et al., 2017](https://arxiv.org/abs/1706.03741))` |
| Empirical finding | "Reduced X by Y% ([Author, Year](url))" |
| Org / lab | `[Anthropic](https://anthropic.com)` or just the linked name |
| Dataset / benchmark | `MASK benchmark ([github.com/org/repo](url))` or paper link |
| Disproven hypothesis | "X was once thought ([original](url)) but Y showed otherwise ([refutation](url))" |

The pattern: every cited work has at minimum the author + year (or org / project name) and a hyperlink to a primary source (arXiv, DOI, project repo, org website). Bare textual mentions are flagged by P9 (unlinked load-bearing author-year).
