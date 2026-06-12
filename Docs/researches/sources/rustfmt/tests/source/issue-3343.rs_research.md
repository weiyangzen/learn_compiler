# Research: sources/rustfmt/tests/source/issue-3343.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 47 logical lines, 1056 bytes, and a maximum line length of 62 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, imports/use ordering, string/comment wrapping.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#[cfg(feature = "alloc")]`, `#[fooooo]`, `#[barrrrr]`, `#[cfg(not(all(`.
- Test/config directives observed near the top of the file: `// rustfmt-inline_attribute_width: 50`, `#[cfg(feature = "alloc")]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.

## Dependencies
- Import-like dependencies declared directly: `use core::slice;`, `use total_len_is::_50__;`, `use total_len_is::_51___;`, `extern crate len_is_50_;`, `extern crate len_is_51__;`, `use core::convert;`, `use total_len_is_::_51______;`.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3343.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3343.rs_research.md`.
- Parsed surface metrics: 0 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 7 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
