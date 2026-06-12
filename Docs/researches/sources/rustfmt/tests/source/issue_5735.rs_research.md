# Research: sources/rustfmt/tests/source/issue_5735.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 6 logical lines, 102 bytes, and a maximum line length of 27 characters. Key formatting pressure points detected here are: attributes, macro definitions or invocations, struct/enum/type layout, pattern or match formatting, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `find_errors`.
- Types and traits: structs `A`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `vec`.
- Attributes/directives present in the syntax stream include: `#[debug_format = "A({})"]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `find_errors` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue_5735.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue_5735.rs_research.md`.
- Parsed surface metrics: 1 functions, 1 structs, 0 enums, 0 traits, 0 impl blocks, 1 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
