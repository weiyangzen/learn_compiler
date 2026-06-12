# Research: sources/rust/tests/ui/lint/opaque-ty-ffi-unsafe.rs

## Purpose
opaque-ty-ffi-unsafe.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises improper_ctypes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: improper_ctypes
- crate attributes: #![feature(type_alias_impl_trait)], #![deny(improper_ctypes)]
- item attributes: #[define_opaque(A)]
- referenced APIs/types: extern
- declared items: type A, fn main

## Control Flow
- Source-level flow centers on FFI declarations, impl placement and method resolution.
- Key declarations encountered by the compiler include type A, fn main.
- The first diagnostic expectation is `//~^ ERROR \`extern\` block uses type \`A\`, which is not FFI-safe [improper_ctypes]`, anchoring the lint flow for this test.

## Dependencies
- feature gates: type_alias_impl_trait

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
