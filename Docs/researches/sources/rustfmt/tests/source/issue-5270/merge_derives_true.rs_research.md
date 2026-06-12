# Research: sources/rustfmt/tests/source/issue-5270/merge_derives_true.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 62 logical lines, 1162 bytes, and a maximum line length of 41 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, module declarations, struct/enum/type layout.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs `DoNotMergeDerives`, `DoNotMergeDerivesSkipInMiddle`, `DoNotMergeDerivesSkipAtEnd`, `MergeDerives`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#[rustfmt::skip::attributes(derive)]`, `#[allow(dead_code)]`, `#[derive(StructField)]`, `#[derive(Clone)]`, `#![rustfmt::skip::attributes(derive)]`.
- Test/config directives observed near the top of the file: `// rustfmt-merge_derives:true`, `#[rustfmt::skip::attributes(derive)]`, `#[allow(dead_code)]`, `#![rustfmt::skip::attributes(derive)]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- Module declarations in this file: `inner_attribute_derive_skip`, `outer_attribute_derive_skip`, `no_derive_skip`. These may resolve to sibling files when the rustfmt test harness follows modules.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- reordering imports or modules can change the expected fixture output even when Rust semantics are unchanged.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue-5270/merge_derives_true.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue-5270/merge_derives_true.rs_research.md`.
- Parsed surface metrics: 0 functions, 4 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
