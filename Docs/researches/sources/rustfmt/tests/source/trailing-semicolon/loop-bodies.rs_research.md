# Research: sources/rustfmt/tests/source/trailing-semicolon/loop-bodies.rs

## Purpose
Exercises trailing comma and trailing semicolon handling across expressions, patterns, and item lists. The file is a source-side rustfmt test input with 36 logical lines, 399 bytes, and a maximum line length of 32 characters. Key formatting pressure points detected here are: comments/doc comments, macro definitions or invocations, pattern or match formatting, control-flow expressions.

## Important APIs/Data Structures
- Functions: `main`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions `dummy`; invocations `println`, `dummy`.
- Test/config directives observed near the top of the file: `// rustfmt-edition: 2024`, `// rustfmt-style_edition: 2027`.

## Control Flow
The fixture includes while loops, while-let loops, for loops, loop expressions. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `main` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/trailing-semicolon/loop-bodies.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/trailing-semicolon/loop-bodies.rs_research.md`.
- Parsed surface metrics: 1 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 2 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
