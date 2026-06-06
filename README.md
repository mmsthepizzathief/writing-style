# writing-style

A Claude Code plugin that applies a strict writing-style discipline to any prose Claude generates for a human reader — documentation, RFP responses, emails, commit messages, error messages, explanations, reports, UI copy, and code comments.

The skill eliminates filler, verbal overkill, hedging, AI-flavored meta-claims, and bare adjectives posing as evidence. It enforces active voice, citation discipline, and a no-em-dash, no-rhetorical-escalation house style.

## What's inside

One skill, `writing-style`, with thirteen reference files covering specific rules in depth:

- Slop-word blacklist and rewrites
- Verbose phrase substitutions
- Bare-adjectives and coined-noun replacement tables
- Citation format and anchoring rules
- Funder vocabulary (ARIA, Schmidt, SFF) and RFP self-reference bans
- Plain-language summary structure
- Enumeration label conventions
- Ghost-artifact grounding rules
- Section-structure inside portal fields

## Installation

### From the marketplace (recommended)

```text
/plugin marketplace add mmsthepizzathief/writing-style
/plugin install writing-style@writing-style
```

### From a local clone

```bash
git clone https://github.com/mmsthepizzathief/writing-style.git
```

Then in Claude Code:

```text
/plugin marketplace add /path/to/writing-style
/plugin install writing-style@writing-style
```

## Usage

Once installed, the skill activates automatically whenever Claude generates prose for human reading. No slash command needed — the description's trigger phrasing handles invocation.

To force activation, mention writing or ask for a draft:

> "Draft an RFP response section on..."
> "Write a paragraph explaining..."
> "Review this prose for style violations."

## When this skill is opinionated

Some rules are universal (no em dashes, active voice, no fake analysis). Many rules are specific to research-grant RFP responses (funder vocabulary, pre-registered thresholds, no funder-cap rationale, plain-language summary structure). Both apply when Claude detects RFP context; the universal rules apply to everything else.

If a rule conflicts with your project's house style, override it in your own `CLAUDE.md` — user instructions take precedence over skills.

## License

MIT — see [LICENSE](LICENSE).
