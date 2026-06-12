# Research: sources/rustfmt/tests/source/issue-3665/lib.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 33 logical lines, 737 bytes, and a maximum line length of 73 characters. Key formatting pressure points detected here are: attributes, module declarations, struct/enum/type layout.

## Important APIs/Data Structures
- Functions: `main`, `doesnt_mater`, `more`, `foo`, `bar`.
- Types and traits: structs `S`, `B`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#![rustfmt::skip::attributes(skip_mod_attr)]`, `#[rustfmt::skip::attributes(other, skip_attr)]`, `#[other(should,`, `#[skip_attr(should, skip,`, `#[skip_mod_attr(should, skip,`, `#[not_skip(not,`, `#[other(should, not, skip,`.
- Test/config directives observed near the top of the file: `#![rustfmt::skip::attributes(skip_mod_attr)]`, `#[rustfmt::skip::attributes(other, skip_attr)]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `main`, `doesnt_mater`, `more`, `foo`, `bar` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `sub_mod`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.
Module children referenced by `mod` statements include `sub_mod`, so changes can affect multi-file formatting traversal.

## Risks
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-3665/lib.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-3665/lib.rs_research.md`.
- Parsed surface metrics: 5 functions, 2 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
