# Research: sources/rust/src/tools/clippy/clippy_lints/src/four_forward_slashes.rs

## Purpose
Implements `FOUR_FORWARD_SLASHES`, a suspicious lint for `////` comments that look like mistyped outer doc comments.

## Important APIs/Data Structures
`FourForwardSlashes` is a `LateLintPass`. `contains_bare_cr` prevents machine fixes when source text contains bare carriage returns that doc comments cannot accept.

## Control Flow
For each non-expanded item, the pass builds a span covering doc attributes and the item start, then walks preceding source lines backwards until a non-comment/non-attribute line. It records trimmed lines beginning with exactly four slashes, excluding `/////` and `////!`. It emits multipart suggestions replacing the first four slashes with three unless bare CR characters are present.

## Dependencies
Uses source map line access, HIR item attributes, span source-text checks, `itertools::tuple_windows`, and diagnostics.

## Integration Points
Runs late but primarily uses raw source lines before item spans. It complements rustdoc/doc-comment linting.

## Risks
Line-ending handling is delicate, and the code manually appends `\n` to replacements. It intentionally scans only contiguous comment/attribute lines immediately above items.

## Test/Build Signals
Tests should cover single and multiple `////` comments, `/////` and `////!` exclusions, attributes between comments and items, bare CR suppression, macro expansions, and line-ending behavior.
