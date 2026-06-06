# Slop-Word Blacklist (P24)

A short list of words that trigger an "AI smell" in reviewer reading even when defined inline. Strip on the way into the response **regardless of source** — brain dumps and AI-thinking-partner conversations often use these words; the response must not.

| Banned word | Why it reads as AI slop | Plain substitution |
| --- | --- | --- |
| **substrate** (as "the substrate", "language model substrate", "persona-to-substrate") | LLM-coined framing that loads the word with conceptual baggage the reader has to unpack. Real distinction (assistant persona vs base model) survives without the word. | the base model / the language model / the model |
| **primitive** (as a bare noun for the proposal's own deliverable: "the SelfIE primitive", "a primitive for X") | Heavily flagged in James-style human reviews. | the adapter / the method / the technique / the artifact / the tool |
| **machinery** (as in "adapter machinery", "the same machinery") | Reads as filler that adds importance without substance. | the adapter / the method / the approach / the same technique |
| **prongs** (as the framing for parallel parts: "Two prongs, both ...", "Prong 1 / Prong 2") | Strongly flagged. Combined with the "Two X, both Y" construction (see Anti-Pattern: Two-X-Both Opener). | go directly to the items: "First, ... Second, ..." or describe each part on its own |
| **deconfusion**, **deconfusing** | Coined fake-jargon. James: "Is this really a word?" | the clearer framing / the framing that distinguishes ... / clarifies / disambiguates |
| **scaffolding** (used as a metaphor for "framework") | Reads as AI register. | the framework / the structure / the supporting work |
| **structurally** (as filler before an adjective: "structurally different", "structurally distinct") | Adds no information. James: "doesn't add anything". | drop the word, or say "fundamentally different" if you mean "different in kind" |

**Established term-of-art exceptions (NOT slop):**

- **safety primitive** — established SFF / alignment-field vocabulary (e.g., "a deployable safety primitive"). The compound is the term-of-art; the bare "primitive" is what's banned.
- **structurally isolates / structurally aligns / structurally separates** — `structurally` modifying a specific verb to claim a real mechanism. Different from the adjective-filler use.

**Test:** before submitting, grep body prose for these tokens. Any hit needs a rewrite or a documented exception.

**Why the ban applies regardless of source:**

The slop-word ban applies even when the brain dump uses these words. The brain dump is internal thinking — often a transcript with an AI thinking partner, which inherits the LLM's preferred register. The response is reader-facing. The pipeline followed brain-dump fidelity (P13) faithfully on a previous run and inherited "substrate", "machinery", and "Two prongs, both ..." straight from a Claude conversation in the brain dump; human reviewers (James) flagged every one. **Translate the substance, not the words.**

## "Two X, both Y" parallel construction

Slop:
> Two prongs, both using the trained adapter as a training signal during finetuning. The first prong addresses persona-to-persona deception: ... The second prong addresses persona-to-substrate calibration: ...

Why it reads AI-sloppy: pre-announces a dual structure, then labels the two halves, then describes each. Human reviewers flag this immediately ("very AI-sloppy phrasing i.e. 'Two X, both ...'").

Rewrites:

(a) Drop the announcement, go directly:
> First, the adapter signal penalizes persona-to-persona deception during finetuning ... Second, for persona-to-substrate calibration, the same adapter trains ...

(b) State the unified method, then list applications:
> During finetuning, the adapter signal applies in two settings. For persona-to-persona deception, ... For confabulation, ...

(c) Just describe each on its own line, no preamble:
> **Workstream 2a: Steering persona-to-persona deception.** ... **Workstream 2b: Calibration to the base model.** ...

**Rule:** No "Two/Three X, both/all Y" opener at the start of a workstream, paragraph, or after a bold-inline label. Go directly into the first item.

**Test:** scan for `^Tw(o|in)\s+\w+,?\s+both\b` and `^Three\s+\w+,?\s+all\b` at the start of any sentence or directly after a bold-inline label.

## Word-misuse / confidently wrong verbs

Anti-pattern: the AI uses a directional verb (*requires, allows, prevents, enables, mandates, permits, forbids*) in a context where its semantic direction is backwards or unclear.

Example flagged by reviewer: "where licensing requires" used to mean "where licensing allows" — the licensing doesn't *require* an action, it *allows* it. The sentence reads confidently but means the opposite of what the writer intended.

**Rule:** every directional/modal verb in body prose must point the right way for the claim. When in doubt, drop the verb and rewrite simply ("with permissive licensing" instead of "where licensing requires/allows ...").
