# Research: sources/rustfmt/tests/source/struct_field_doc_comment.rs

## Purpose
Exercises comment and markdown wrapping behavior, with emphasis on itemized blocks, doc comments, or comment placement. The file is a source-side rustfmt test input with 72 logical lines, 1240 bytes, and a maximum line length of 52 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, struct/enum/type layout, string/comment wrapping.

## Important APIs/Data Structures
- Functions: none declared directly.
- Types and traits: structs `MyTuple`, `MyStruct`; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#[cfg(unix)] // some comment`, `#[cfg(not(unix))] /*block comment */`, `#[cfg(unix)]`, `#[cfg(not(unix))]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/struct_field_doc_comment.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/struct_field_doc_comment.rs_research.md`.
- Parsed surface metrics: 0 functions, 2 structs, 0 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
