# Research: sources/rust/tests/ui/lint/lint-enum-intrinsics-non-enums.rs

## Purpose
lint-enum-intrinsics-non-enums.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises the lint behavior encoded by the file name and attributes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- crate attributes: #![feature(variant_count)]
- referenced APIs/types: discriminant, variant_count
- declared items: use std, enum SomeEnum, struct SomeStruct, fn generic_discriminant, fn generic_variant_count, fn test_discriminant, plus 2 more

## Control Flow
- Source-level flow centers on constant/static item handling.
- Key declarations encountered by the compiler include use std, enum SomeEnum, struct SomeStruct, fn generic_discriminant, fn generic_variant_count, fn test_discriminant, plus 2 more.
- The first diagnostic expectation is `//~^ error: the return value of \`mem::discriminant\` is unspecified when called with a non-enum type`, anchoring the lint flow for this test.

## Dependencies
- imports: use std::mem::{discriminant, variant_count}
- feature gates: variant_count
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: 9 annotated lines
