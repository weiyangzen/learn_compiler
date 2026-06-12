# Research: sources/rustfmt/tests/source/normalize_doc_attributes_should_not_imply_format_doc_comments.rs

## Purpose
Exercises comment and markdown wrapping behavior, with emphasis on itemized blocks, doc comments, or comment placement. The file is a source-side rustfmt test input with 15 logical lines, 277 bytes, and a maximum line length of 82 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo`, `bar`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#![cfg_attr(not(dox), feature(cfg_target_feature, target_feature, stdsimd))]`, `#![cfg_attr(not(dox), no_std)]`, `#[doc = "Bar documents"]`.
- Test/config directives observed near the top of the file: `// rustfmt-normalize_doc_attributes: true`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `foo`, `bar` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/normalize_doc_attributes_should_not_imply_format_doc_comments.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/normalize_doc_attributes_should_not_imply_format_doc_comments.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
