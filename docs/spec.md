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

Computational approaches to sarcasm detection and generation demonstrate that sarcasm is a distinct controllable dimension in text generation, separate from formality and warmth. However, sarcasm cannot be meaningfully controlled via a single intensity integer.

**Sarc7 Framework (Xiong et al., ACL WiNLP 2025)** identifies seven sarcasm subtypes (self-deprecating, brooding, deadpan, polite, obnoxious, raging, manic) and proves that controlling sarcasm requires composite dimensions — incongruity, shock value, and emotional context — not a scalar.

**Implication for voice.md:** The current `sarcasm: 0-10` token is a pragmatic simplification. Future spec versions should evolve to a composite:

```yaml
sarcasm:
  type: deadpan      # subtype from Sarc7 taxonomy
  shock_value: 2     # how surprising the incongruity
  incongruity: 7     # gap between literal and intended meaning
  intensity: 5       # overall frequency
```

For now, the scalar token is sufficient for most brand use cases where sarcasm type is consistent (e.g., always deadpan understatement).

**Citations:**
- Xiong, L., Gao, R., Jeong, A., et al. (2025). Sarc7: Evaluating Sarcasm Detection and Generation with Seven Types. *ACL (WiNLP)*.
- Wallace, B., Choudhury, S., & Yang, Y. (2023). Sarcasm in NLP: A Survey. *ACM Computing Surveys*.

### Persona Consistency Under Cognitive Load

PersonaGym (Samuel et al., EMNLP 2025) evaluates LLMs across 200 personas and 10,000 questions. Critical findings:

- **Linguistic Habits** is universally the hardest persona task — every model scored below 4.0
- Model scale does NOT improve consistency: GPT-4.1 scored identically to LLaMA-3-8b
- Structured token-based descriptions significantly outperform prose descriptions
- Cognitive load from dense prose causes semantic drift — agents lose their voice mid-output

**Implication for voice.md:** This is the primary empirical justification for the format. 800-word prose brand guidelines cause exactly the drift PersonaGym measures. Structured key-value tokens reduce in-context cognitive load — the agent executes against parameters instead of interpreting narrative.

**Citation:** Samuel, V., Zou, H.P., Zhou, Y., et al. (2025). PersonaGym: Evaluating Persona Agents and LLMs. *Findings of EMNLP*.

### VAD as Controllable Parameters

Valence/Arousal/Dominance dimensions from sentiment research (Mehrabian 1980) map directly to voice.md's core tokens:

- **Valence** → `warmth` (pleasant, approachable vs. cold)
- **Arousal** → `intensity` (high-energy, reactive vs. calm, flat)
- **Dominance** → `formality` (assertive, authoritative vs. casual, deferential)

Choudhury et al. (IJCNLP-AACL 2025) prove LLMs decompose numeric VAD scales into stylistic outputs more precisely than lexical descriptions, while humans align better with explicit words. This validates voice.md's dual-layer architecture: numeric tokens for the machine, prose rationale for the human.

**Citations:**
- Mehrabian, A. (1980). *Pleasure-Arousal-Dominance*.
- Choudhury, S.H., Kumar, A., & Martin, L.J. (2025). Evaluating Human-LLM Representation Alignment. *IJCNLP-AACL*.
- Russell, J. A. (1980). A circumplex model of affect. *JPSP*, 39(6), 1161.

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

## Implementation Notes

### Attribute Collapse

When interpreting voice.md tokens at execution time, implementations must account for **Attribute Collapse** (Zhong et al., EMNLP 2023). This occurs when control strength for a stylistic attribute exceeds a structural threshold, causing text fluency to degrade irrecoverably — analogous to audio clipping.

**Practical guidance:** A token value of `intensity: 10` should NOT be interpreted as "force 100% intensity vocabulary." It means "bias strongly toward high-intensity language while maintaining fluency." Implementations should use balanced decoding (e.g., Air-Decoding) rather than hard vocabulary constraints.

**Citation:** Zhong, T., Wang, Q., Han, J., et al. (2023). Air-Decoding: Attribute Distribution Reconstruction for Decoding-Time CTG. *EMNLP*.

### Translation Middleware

For closed-model APIs (OpenAI, Anthropic) that don't expose decoding-time intervention, voice.md tokens must be translated:

1. **Token → System Prompt:** Parse YAML tokens into rigid, bulleted system prompt constraints
2. **VAD → API Parameters:** High arousal → higher temperature; high formality → lower temperature + higher presence_penalty
3. **Post-Generation Validation:** Check output against `banned_phrases` and token thresholds; re-prompt on violations

### Malleable Prompting Evidence

Zhang et al. (UIST 2026) prove that numeric parameter controls (sliders, toggles) produce more precise LLM output than natural language style descriptions. voice.md's token format is the file-based equivalent of Malleable Prompting's GUI widgets.

**Citation:** Zhang, C., Liu, Y., Nie, L., et al. (2026). From Words to Widgets for Controllable LLM Generation. *UIST*.

---

## Compatibility

The linter accepts unknown tokens with a warning. Unknown sections in the markdown body are preserved. This ensures forward compatibility as the spec evolves.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| alpha | 2026-05-13 | Initial spec draft |
