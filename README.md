# voice.md

A structured format for describing brand voice to AI agents. voice.md gives agents a persistent, machine-readable understanding of how to sound.

Like [design.md](https://github.com/google-labs-code/design.md) does for visual design tokens, voice.md combines structured voice tokens (YAML front matter) with human-readable rationale (markdown prose) — so any LLM agent can generate brand-consistent content without guessing.

## Why

Brands are increasingly using LLMs to generate tweets, blog posts, newsletters, support replies, and more. The current approach is prose-style brand guidelines in a system prompt — 800 words of "be conversational but not salesy, understated but not boring."

This doesn't scale. Prose is ambiguous under cognitive load. Different agents interpret the same guidelines differently. There's no way to lint, diff, or version-control tone changes.

voice.md fixes this by encoding voice as **tokens with values**:

```yaml
---
name: Hardware Hunter
intensity: 3
formality: 2
warmth: 3
sarcasm: 5
emoji_freq: 1
channel_overrides:
  twitter:
    intensity: 3
    formality: 1
    capitalization: strict_lower
  newsletter:
    intensity: 4
    formality: 5
    sarcasm: 4
agent_overrides:
  hunter:
    intensity: +1
    personality_moments: frequent
  greg:
    formality: +1
    thoroughness: high
---
```

Tokens give agents exact values. Prose tells them why those values exist and how to apply them.

## Features

- **Machine-readable tokens** — LLMs parse structured parameters more consistently than prose
- **Per-channel overrides** — Twitter, newsletter, blog, Reddit, support all get different voice profiles
- **Per-agent overrides** — multiple agents can write under the same brand with controlled variation
- **Linting** — validate a voice.md against the spec, check for contradictions, surface findings
- **Diffing** — compare two versions of a voice system and detect token-level regressions
- **Export** — convert tokens to system prompt fragments, API parameters, or other formats
- **Research-backed** — token dimensions grounded in Aaker's Brand Personality, VAD sentiment theory, and LLM persona consistency research

## Spec Status

**Alpha.** The token schema, linter, and export tooling are under active development. Expect changes.

See [docs/spec.md](docs/spec.md) for the full specification.

## Install

```bash
npm install voice.md
```

Or run directly:

```bash
npx voice.md lint VOICE.md
```

## CLI

```bash
# Validate a voice.md file
npx voice.md lint VOICE.md

# Compare two versions
npx voice.md diff VOICE.md VOICE-v2.md

# Export to system prompt format
npx voice.md export --format system-prompt VOICE.md

# Print the spec
npx voice.md spec
```

## Token Dimensions

| Token | Type | Description |
|-------|------|-------------|
| `intensity` | 1-10 | How strongly the brand expresses opinions and reactions |
| `formality` | 1-10 | Formal register (1=text message, 10=white paper) |
| `warmth` | 1-10 | Empathy and approachability |
| `sarcasm` | 0-10 | Dry humor, irony, understatement |
| `emoji_freq` | 0-10 | Emoji usage frequency |
| `capitalization` | enum | `strict_lower`, `sentence`, `proper`, `title` |
| `swearing` | enum | `never`, `rare`, `casual`, `frequent` |
| `self_promo` | enum | `never`, `minimal`, `moderate`, `open` |

Dimension choices grounded in research — see [docs/spec.md#research-basis](docs/spec.md#research-basis) for citations.

## Quick Start

Create a `VOICE.md` file in your project:

```yaml
---
name: Your Brand
intensity: 5
formality: 3
warmth: 6
sarcasm: 4
emoji_freq: 2
swearing: never
channel_overrides:
  twitter:
    formality: 2
    capitalization: strict_lower
  support:
    warmth: 8
    formality: 3
---
```

Add prose sections for context:

```markdown
## Overview
A friendly but knowledgeable voice. We explain complex things simply
without talking down to anyone.

## Channel Notes
- **Twitter**: Punchy, lowercase, data-first
- **Support**: Patient, thorough, never robotic
```

Then lint it:

```bash
npx voice.md lint VOICE.md
```

## Examples

- [`examples/hardware-hunter.md`](examples/hardware-hunter.md) — Real-world brand voice for a hardware deal alerting service (multiple agents, Tuesday Protocol, full banned language list)
- [`examples/simple.md`](examples/simple.md) — Minimal example for a straightforward brand voice

## Research

The token dimensions are grounded in academic research:

- **Aaker (1997)** — Brand Personality Dimensions (Sincerity, Excitement, Competence, Sophistication, Ruggedness)
- **VAD Sentiment** — Valence/Arousal/Dominance as controllable generation parameters
- **PersonaGym (ACL 2025)** — LLM persona consistency under cognitive load
- **Design Tokens (W3C DTCG)** — Format and versioning lessons from visual design tokens

Full research dossier: [`research/`](research/)

## Related

- [design.md](https://github.com/google-labs-code/design.md) — The visual design equivalent. voice.md borrows its dual-layer architecture (tokens + prose).
- [W3C Design Tokens Format](https://tr.designtokens.org/) — The standard voice.md's token structure draws from.

## License

MIT
