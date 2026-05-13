# voice.md Specification

**Version:** alpha  
**Status:** Active development  

## Overview

voice.md is a file format that combines machine-readable voice tokens (YAML front matter) with human-readable voice rationale (markdown prose). Tokens give agents exact values for how to sound. Prose tells them why those values exist and how to apply them.

This spec defines the token schema, valid structure, and rules for parsing a voice.md file.

---

## File Structure

A voice.md file has two layers:

1. **YAML front matter** — Machine-readable voice tokens, delimited by `---` fences at the top of the file.
2. **Markdown body** — Human-readable rationale organized into `##` sections.

The tokens are the normative values. The prose provides context for how to apply them.

```yaml
---
name: Brand Name
description: "Optional one-line description"
intensity: 5
formality: 3
warmth: 5
sarcasm: 3
emoji_freq: 2
capitalization: sentence
swearing: never
self_promo: minimal
channel_overrides:
  twitter:
    formality: 1
    capitalization: strict_lower
    emoji_freq: 1
  newsletter:
    formality: 5
    sarcasm: 2
agent_overrides:
  agent_name:
    intensity: +1
    thoroughness: high
banned_phrases:
  - "incredible"
  - "game-changing"
  - "AI-powered"
  - "leverage"
---
```

```markdown
## Overview
Brand rationale goes here...

## Channel Notes
Per-channel guidance...

## Tone Examples
✅ Good examples
❌ Bad examples
```

---

## Token Schema

### Required Tokens

| Token | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | required | Brand/product name |
| `intensity` | integer (1-10) | 5 | How strongly the brand expresses opinions and emotional reactions. 1 = flat/bland, 10 = unhinged hype. |
| `formality` | integer (1-10) | 5 | Linguistic register. 1 = text message from a friend, 5 = professional email, 10 = academic paper. |
| `warmth` | integer (1-10) | 5 | Empathy, approachability, human-ness. 1 = cold/corporate, 10 = your best friend. |

### Optional Tokens

| Token | Type | Default | Description |
|-------|------|---------|-------------|
| `description` | string | `null` | One-line brand description |
| `sarcasm` | integer (0-10) | 3 | Dry humor, irony, understatement as humor. 0 = earnest, 10 = fully sardonic. |
| `emoji_freq` | integer (0-10) | 3 | Emoji usage frequency. 0 = never, 10 = every sentence. |
| `capitalization` | enum | `sentence` | Default capitalization. Values: `strict_lower`, `sentence`, `proper`, `title` |
| `swearing` | enum | `never` | Swearing tolerance. Values: `never`, `rare`, `casual`, `frequent` |
| `self_promo` | enum | `minimal` | Self-promotional language tolerance. Values: `never`, `minimal`, `moderate`, `open` |

### Structured Tokens

#### `channel_overrides`

Map of channel names to token overrides. Keys are arbitrary channel identifiers (suggestions: `twitter`, `newsletter`, `blog`, `reddit`, `support`, `website`, `sms`, `email`).

```yaml
channel_overrides:
  twitter:
    formality: 1
    capitalization: strict_lower
    emoji_freq: 1
    swearing: casual
  newsletter:
    formality: 5
    sarcasm: 2
    emoji_freq: 0
  reddit:
    self_promo: never
    warmth: 4
```

Override tokens can be any core token (intensity, formality, warmth, sarcasm, emoji_freq, capitalization, swearing, self_promo). Numeric values **replace** the default. Integer tokens also support **relative adjustments** with `+`/`-` prefix:

```yaml
channel_overrides:
  twitter:
    formality: -2    # decreases formality by 2 from default
    sarcasm: +1      # increases sarcasm by 1 from default
```

#### `agent_overrides`

Map of agent names to token overrides. Used when multiple agents write under the same brand with controlled variation.

```yaml
agent_overrides:
  hunter:
    intensity: +1
    personality_moments: frequent
  greg:
    formality: +1
    thoroughness: high
```

Core token overrides work the same as channel_overrides (absolute or relative). Additional agent-specific keys are accepted with a warning — they are not part of the voice.md spec but are preserved for agent-specific configuration.

#### `banned_phrases`

List of phrases, words, or patterns that must never appear in brand output.

```yaml
banned_phrases:
  - "incredible"
  - "game-changing"
  - "AI-powered"
  - "leverage"
  - "RUN don't walk"
  - "click here to"
```

Supports plain strings and basic glob patterns (`*powered*` matches "AI-powered", "smart-powered", etc.).

---

## Markdown Body Sections

Prose sections use `##` headings. The following sections have defined semantics:

| # | Section | Purpose |
|---|---------|---------|
| 1 | Overview | Brand identity, positioning, the "person" the brand would be |
| 2 | Channel Notes | Per-channel behavior beyond what tokens capture |
| 3 | Tone Examples | ✅/❌ examples of good vs. bad output |
| 4 | Banned Language | Expanded banned phrase rationale (banned_phrases tokens are the normative list) |
| 5 | Agent Notes | Per-agent behavior, workflow, quality gates |
| 6 | Edge Cases | How to handle corrections, OOS updates, mistakes, disclosures |

Sections can be omitted. Unknown section headings are preserved without error. Duplicate section headings produce an error.

---

## Research Basis

Token dimensions are grounded in the following research:

### Intensity ↔ Aaker's "Excitement" Dimension

Aaker (1997) defines Excitement as a brand personality dimension encompassing daring, spirited, imaginative, and up-to-date traits. Our `intensity` token operationalizes this as a controllable scalar for generated text.

**Citation:** Aaker, J. L. (1997). Dimensions of Brand Personality. *Journal of Marketing Research*, 34(3), 347-356.

### Formality ↔ Register Theory

Linguistic register theory (Halliday 1978, Joos 1961) describes systematic variation in language formality. The `formality` token maps to Joos's five registers (frozen → formal → consultative → casual → intimate), normalized to a 1-10 scale.

**Citation:** Joos, M. (1961). *The Five Clocks*. International Journal of American Linguistics.

### Warmth ↔ Aaker's "Sincerity" Dimension

Aaker's Sincerity dimension (down-to-earth, honest, wholesome, cheerful) maps to perceived warmth in interpersonal communication (Fiske et al. 2007).

**Citation:** Fiske, S. T., Cuddy, A. J., Glick, P., & Xu, J. (2002). A model of (often mixed) stereotype content. *Journal of Personality and Social Psychology*, 82(6), 878.

### Sarcasm ↔ Computational Humor Research

Computational approaches to sarcasm detection and generation (Wallace et al. 2023, Tay et al. 2022) demonstrate that sarcasm is a distinct controllable dimension in text generation, separate from formality and warmth.

**Citation:** Wallace, B., Choudhury, S., & Yang, Y. (2023). Sarcasm in NLP: A Survey. *ACM Computing Surveys*.

### Persona Consistency Under Cognitive Load

PersonaGym (ACL 2025) demonstrates that LLM persona consistency degrades under cognitive load — structured token-based descriptions outperform prose descriptions for maintaining consistent persona across long outputs and multiple turns.

**Citation:** PersonaGym / PersonaScore, ACL 2025.

### VAD as Controllable Parameters

Valence/Arousal/Dominance dimensions from sentiment research (Russell 1980, Bradley & Lang 1994) have been shown to correlate with controllable parameters in style transfer and conditional text generation.

**Citation:** Russell, J. A. (1980). A circumplex model of affect. *Journal of Personality and Social Psychology*, 39(6), 1161.

### Token Format Inspiration

The dual-layer structure (YAML tokens + markdown prose) and versioning approach draws from the W3C Design Tokens Community Group format and Google Labs' design.md specification.

---

## Linting Rules

| Rule | Severity | What it checks |
|------|----------|----------------|
| `missing-name` | error | No `name` token defined |
| `missing-required` | error | Missing required tokens (intensity, formality, warmth) |
| `token-range` | error | Numeric token outside valid range (1-10 or 0-10) |
| `invalid-enum` | error | Enum token not in allowed values |
| `override-resolution` | warning | Relative override pushes token outside 1-10 range |
| `channel-conflict` | warning | Channel override contradicts channel notes prose |
| `banned-in-examples` | warning | ❌ examples don't contain any banned_phrases entries |
| `agent-overlap` | warning | Agent overrides produce identical voice profiles |
| `token-summary` | info | Summary of defined tokens and overrides |

---

## Compatibility

The linter accepts unknown tokens with a warning. Unknown sections in the markdown body are preserved. This ensures forward compatibility as the spec evolves.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| alpha | 2026-05-13 | Initial spec draft |
