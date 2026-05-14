# Research Dossier

Grounding for the voice.md token dimensions and architectural decisions.

## Overview

This dossier summarizes the academic and industry research that informs the voice.md specification. The token schema is not arbitrary — each dimension maps to established frameworks in computational linguistics, sentiment theory, and LLM persona consistency research.

## Core Research Areas

### 1. Aaker's Brand Personality Dimensions → intensity, formality, warmth, sarcasm

**Aaker (1997).** *Dimensions of Brand Personality.* Journal of Marketing Research, 34(3).

The foundational framework. Five dimensions: Sincerity, Excitement, Competence, Sophistication, Ruggedness.

**Pitt et al. (2006).** Operationalized Aaker's dimensions into an 833-word synonym dictionary enabling automated, dictionary-based extraction of brand personality from text. Proves that abstract brand dimensions can be translated into hard inclusion/exclusion vocabulary lists.

**Mapping to voice.md tokens:**
- Excitement → `intensity` (how strongly the brand expresses reactions)
- Competence + Sophistication → `formality` (linguistic register)
- Sincerity → `warmth` (empathy, approachability)
- (Inverted) Ruggedness → `sarcasm` (dry humor vs. blunt force)

### 2. LLM Persona Consistency → structured tokens over prose

**PersonaGym / PersonaScore (Samuel et al., EMNLP 2025).** Evaluates LLMs on five persona tasks across 200 personas and 10,000 questions. Key findings:

- **Linguistic Habits** is universally the hardest task for LLMs — every model scored below 4.0
- Model scale does NOT solve consistency: GPT-4.1 scored identically to LLaMA-3-8b
- Claude 3.5 Sonnet showed only 2.97% improvement over GPT-3.5
- Structured parameters significantly outperform natural language descriptions

**Implication:** voice.md's token format directly addresses this. Agents no longer parse 800-word prose to deduce linguistic habits — they execute against a structured parameter matrix.

### 3. Valence/Arousal/Dominance (VAD) → controllable emotion parameters

**Mehrabian (1980).** PAD framework — the continuous numeric representation of emotion.

**Choudhury et al. (IJCNLP-AACL 2025).** Proves LLMs decompose numeric VAD scales into specific stylistic outputs more precisely than lexical descriptions, but humans align best with explicit English words.

**Implication:** voice.md uses numeric tokens under the hood (for LLM precision) with human-readable prose alongside (for human comprehension). The dual-layer architecture serves both audiences.

VAD maps to voice.md: Valence → warmth, Arousal → intensity, Dominance → formality.

### 4. W3C Design Tokens (DTCG) → structural blueprint

**W3C DTCG (2025.10 Stable Release).** Defines JSON schema for design token exchange. Key concepts adopted by voice.md:

- `$value` + `$type` for every token (strict typing)
- `$description` for human rationale alongside machine data
- Alias references (`{base.formality}` → `{channel.formality}`)
- Composite tokens (grouping related sub-properties)

### 5. Controllable Text Generation → decoding-time parameter control

**Air-Decoding (Zhong et al., EMNLP 2023).** Identifies "Attribute Collapse" — when control strength exceeds a structural threshold, text fluency degrades irrecoverably. Like audio clipping: turn the bass to 11 and it destroys the whole signal.

**Implication:** voice.md numeric tokens must be interpreted as guidance, not absolute constraints. An `intensity: 10` token doesn't mean "force 100% intensity words" — it means "bias strongly toward high-intensity vocabulary while maintaining fluency."

**Malleable Prompting (Zhang et al., UIST 2026).** Proves that translating stylistic preferences into numeric GUI controls (sliders, toggles) produces more precise LLM output than natural language descriptions.

**Attribute Entanglement:** Strong stylistic vectors bleed into other semantic spaces via shared KV attention. Structured, independent tokens help isolate dimensions.

### 6. Computational Sarcasm → composite sarcasm token

**Sarc7 (Xiong et al., ACL WiNLP 2025).** Defines seven sarcasm subtypes: self-deprecating, brooding, deadpan, polite, obnoxious, raging, manic. Proves sarcasm requires composite dimensions (incongruity, shock value, emotion), not a single intensity integer.

**Implication:** voice.md's `sarcasm` token is currently a scalar (0-10). Future versions should evolve to a composite:
```yaml
sarcasm:
  type: deadpan
  shock_value: 2
  incongruity: 7
  intensity: 5
```

### 7. Commercial Tooling → the gap voice.md fills

| Tool | Approach | Open Standard? |
|------|----------|----------------|
| Jasper | RAG + prompt templates | No |
| Anyword | CRM-driven predictive scoring | No |
| Writer | Graph-based validator jobs | No |

All three operate as walled gardens. None expose a transportable, version-controllable brand voice specification. voice.md is the first open format that separates voice definition from execution.

## Deployment: The Translation Middleware

For closed-model APIs (OpenAI, Anthropic) that don't expose decoding-time intervention, voice.md requires a middleware layer:

1. **Token Translation:** Parse YAML → construct rigid system prompt constraints
2. **API Parameter Mapping:** VAD vectors → temperature, top_p, frequency_penalty
3. **Post-Generation Validation:** Check output against tokens, re-prompt if violations detected

## Must-Cite Papers

For any academic writeup or formal specification:

1. Aaker (1997) — Brand Personality Dimensions
2. Pitt et al. (2006) — Lexical operationalization of brand personality
3. Samuel et al. (2025) — PersonaGym/PersonaScore (EMNLP)
4. W3C DTCG (2025.10) — Design Tokens Format
5. Zhong et al. (2023) — Air-Decoding / Attribute Collapse (EMNLP)
6. Zhang et al. (2026) — Malleable Prompting (UIST)
7. Xiong et al. (2025) — Sarc7 (ACL WiNLP)
8. Choudhury et al. (2025) — Human-LLM VAD Alignment (IJCNLP-AACL)

## Full Research Report

Generated by Gemini Deep Research Max (2026-05-13): [voice-md-deep-research.md](voice-md-deep-research.md)
