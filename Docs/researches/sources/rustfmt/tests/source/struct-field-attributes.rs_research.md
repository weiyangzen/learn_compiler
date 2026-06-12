# Research: sources/rustfmt/tests/source/struct-field-attributes.rs

## Purpose
Exercises formatting of struct declarations, tuple structs, struct literals, fields, attributes, and related comments. The file is a source-side rustfmt test input with 52 logical lines, 860 bytes, and a maximum line length of 118 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, struct/enum/type layout, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `do_something`, `main`, `new_foo`.
- Types and traits: structs `Foo`, `Fields`, `A`; enums `State`; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations none declared directly.
- Attributes/directives present in the syntax stream include: `#![feature(struct_field_attributes)]`, `#[cfg(test)]`, `#[cfg(feature="include-bar")]`, `#[cfg_attr(feature = "serde_derive", serde(state_with = "::serialization::closure"))] GcPtr<ClosureData>),`, `#[cfg_attr(feature = "serde_derive", serde(state_with = "::base::serialization::shared"))] Arc<Vec<InternedStr>>,`, `#[doc="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"]`.
- Test/config directives observed near the top of the file: `#![feature(struct_field_attributes)]`, `#[cfg(feature="include-bar")]`.

## Control Flow
The fixture is mostly declarative or expression-light. Its formatter value is in item boundaries, token grouping, comments, attributes, imports, or module declarations rather than runtime branching.
Named function bodies or signatures such as `do_something`, `main`, `new_foo` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- field alignment, tuple layout, variants, and trailing commas are sensitive to width heuristics.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/struct-field-attributes.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/struct-field-attributes.rs_research.md`.
- Parsed surface metrics: 3 functions, 3 structs, 1 enums, 0 traits, 0 impl blocks, 0 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
