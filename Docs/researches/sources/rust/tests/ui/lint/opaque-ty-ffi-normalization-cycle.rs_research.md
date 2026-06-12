# Research: sources/rust/tests/ui/lint/opaque-ty-ffi-normalization-cycle.rs

## Purpose
opaque-ty-ffi-normalization-cycle.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises unused, improper_ctypes using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: unused, improper_ctypes
- crate attributes: #![feature(type_alias_impl_trait)], #![allow(unused)], #![deny(improper_ctypes)]
- item attributes: #[define_opaque(AliasA)], #[define_opaque(AliasB)]
- referenced APIs/types: extern
- declared items: trait TraitA, type Assoc, impl TraitA, type Assoc, trait TraitB, type Assoc, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, FFI declarations, impl placement and method resolution.
- Key declarations encountered by the compiler include trait TraitA, type Assoc, impl TraitA, type Assoc, trait TraitB, type Assoc, plus 2 more.
- The first diagnostic expectation is `//~^ ERROR \`extern\` block uses type \`AliasB\`, which is not FFI-safe`, anchoring the lint flow for this test.

## Dependencies
- feature gates: type_alias_impl_trait

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- Expected diagnostics: ERROR=1
