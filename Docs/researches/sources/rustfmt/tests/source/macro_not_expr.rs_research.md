# Research: sources/rustfmt/tests/source/macro_not_expr.rs

## Purpose
Exercises macro definition and macro invocation formatting, including token trees that rustfmt must preserve or rewrite carefully. The file is a source-side rustfmt test input with 7 logical lines, 86 bytes, and a maximum line length of 26 characters. Key formatting pressure points detected here are: macro definitions or invocations.

## Important APIs/Data Structures
- Functions: `main`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions `test`; invocations `test`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `main` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/macro_not_expr.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/macro_not_expr.rs_research.md`.
- Parsed surface metrics: 1 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 1 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
