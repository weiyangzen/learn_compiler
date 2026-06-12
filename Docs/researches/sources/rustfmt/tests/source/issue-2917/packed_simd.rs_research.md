# Research: sources/rustfmt/tests/source/issue-2917/packed_simd.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 63 logical lines, 2103 bytes, and a maximum line length of 91 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, imports/use ordering, module declarations, trait/impl formatting, pattern or match formatting, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `from`, `static_assert_same_number_of_lanes`, `into`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets `From<$source> for $id`, `Into<$id> for $source`; consts none declared directly; statics none declared directly.
- Macros: definitions `impl_from_vector`, `impl_from_vectors`; invocations `test_if`, `interpolate_idents`, `assert_eq`, `impl_from_vector`.
- Attributes/directives present in the syntax stream include: `#[inline]`, `#[test]`.
- Test/config directives observed near the top of the file: `// rustfmt-wrap_comments: true`.

## Control Flow
The fixture includes for loops. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `from`, `static_assert_same_number_of_lanes`, `into` provide the primary entry points for any contained expressions.

## Dependencies
- Import-like dependencies declared directly: `use llvm::simd_cast;`, `use super::*;`.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- where-clauses, generics, associated items, and impl headers can overflow or lose comments if rewritten incorrectly.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-2917/packed_simd.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-2917/packed_simd.rs_research.md`.
- Parsed surface metrics: 3 functions, 0 structs, 0 enums, 0 traits, 2 impl blocks, 4 macro invocations, 2 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
