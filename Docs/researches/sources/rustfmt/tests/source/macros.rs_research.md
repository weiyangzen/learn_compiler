# Research: sources/rustfmt/tests/source/macros.rs

## Purpose
Exercises macro definition and macro invocation formatting, including token trees that rustfmt must preserve or rewrite carefully. The file is a source-side rustfmt test input with 486 logical lines, 14910 bytes, and a maximum line length of 256 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, module declarations, trait/impl formatting, pattern or match formatting, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `main`, `issue_1279`, `issue_1555`, `issue1178`, `issue1739`, `issue_1885`, `issue_1917`, `test`, `issue_1921`, `issue1577`, `issue_3174`, `__bindgen_test_layout_HandleWithDtor_open0_int_close0_instantiation`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets `X`, `Foo`; consts none declared directly; statics `ref`, `ROOTED_TRACEABLES`.
- Macros: definitions `foo`, `try_opt`, `test`, `m`; invocations `itemmacro`, `foo`, `bar`, `baz`, `quux`, `kaas`, `trailingcomma`, `ok`, `noexpr`, `vec`.
- Attributes/directives present in the syntax stream include: `#[$attr:meta] $name:ident) => {}`, `#[doc = "bar"] baz);`, `#[test]`.
- Test/config directives observed near the top of the file: `// rustfmt-normalize_comments: true`, `// rustfmt-format_macro_matchers: true`.

## Control Flow
The fixture includes match arms, if/else branches, if-let branches, for loops, explicit returns, try/question-mark propagation. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `main`, `issue_1279`, `issue_1555`, `issue1178`, `issue1739` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `x`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/macros.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/macros.rs_research.md`.
- Parsed surface metrics: 12 functions, 0 structs, 0 enums, 0 traits, 2 impl blocks, 10 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
