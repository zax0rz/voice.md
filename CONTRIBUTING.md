# Contributing to voice.md

Thanks for your interest! Here's how to get involved.

## Spec Changes

voice.md is in alpha. The token schema and linting rules are evolving. If you want to propose a change:

1. Open an issue describing the proposed change and its use case
2. If it involves new tokens, explain why existing tokens don't cover it
3. If it involves research backing, include citations

We're especially interested in:
- Additional token dimensions with academic grounding
- Real-world examples for the `examples/` directory
- Linter improvements and edge cases
- Export format suggestions (system prompts, API params, framework-specific)

## Examples

Have a real brand voice you've converted to voice.md format? We'd love to include it. Submit a PR to `examples/` with:

- The voice.md file
- A brief description of the brand/product
- Any notes on how agents perform with tokenized vs. prose voice docs

## Code

The linter reference implementation is in `src/linter/`. It's TypeScript. Standard PR process:

1. Fork
2. Create a feature branch
3. Include tests
4. Open PR

## Research

See `research/` for the academic grounding of the token dimensions. If you know of relevant papers we've missed, open an issue or PR.

## Code of Conduct

Be excellent to each other.
