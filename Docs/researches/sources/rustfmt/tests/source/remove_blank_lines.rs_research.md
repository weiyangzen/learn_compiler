# Research: sources/rustfmt/tests/source/remove_blank_lines.rs

## Purpose
Rustfmt source fixture covering the file-specific syntax mix so formatter output can be compared against the expected target fixture. The file is a source-side rustfmt test input with 44 logical lines, 373 bytes, and a maximum line length of 42 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, pattern or match formatting, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `main`, `foo`, `bar`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `println`.
- Attributes/directives present in the syntax stream include: `#![attribute]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `main`, `foo`, `bar` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/remove_blank_lines.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/remove_blank_lines.rs_research.md`.
- Parsed surface metrics: 3 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 1 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
