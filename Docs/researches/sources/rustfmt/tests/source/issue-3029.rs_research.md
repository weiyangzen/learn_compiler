# Research: sources/rustfmt/tests/source/issue-3029.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 94 logical lines, 2033 bytes, and a maximum line length of 97 characters. Key formatting pressure points detected here are: macro definitions or invocations, pattern or match formatting, control-flow expressions.

## Important APIs/Data Structures
- Functions: `keep_if`, `keep_if_let`, `keep_for`, `keep_loop`, `keep_while`, `keep_while_let`, `keep_match`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `unimplemented`, `unreachable`.

## Control Flow
The fixture includes match arms, if/else branches, if-let branches, while loops, while-let loops, for loops. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `keep_if`, `keep_if_let`, `keep_for`, `keep_loop`, `keep_while` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3029.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3029.rs_research.md`.
- Parsed surface metrics: 7 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 2 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
