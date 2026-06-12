# Research: sources/rust/tests/ui/lint/lint-missing-doc.rs

## Purpose
lint-missing-doc.rs is a diagnostic-emitting UI test for Rust UI lint coverage. It exercises missing_docs, warnings, auxiliary crate interaction using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: missing_docs, dead_code
- crate attributes: #![deny(missing_docs)], #![allow(dead_code)], #![feature(associated_type_defaults, extern_types)], #![feature(trait_alias)], #![doc="More garbage"]
- item attributes: #[allow(missing_docs)], #[allow(missing_docs)] pub fn foo4() {}, #[allow(missing_docs)], #[allow(missing_docs)], #[allow(missing_docs)] pub fn foo3() {}, #[allow(missing_docs)], plus 6 more
- referenced APIs/types: Some, extern
- declared items: extern crate missing_docs, type Typedef, type PubTypedef, struct Foo, struct PubFoo, struct PubFoo2, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, FFI declarations, impl placement and method resolution, constant/static item handling.
- Key declarations encountered by the compiler include extern crate missing_docs, type Typedef, type PubTypedef, struct Foo, struct PubFoo, struct PubFoo2, plus 2 more.
- The first diagnostic expectation is `pub type PubTypedef = String; //~ ERROR: missing documentation for a type alias`, anchoring the lint flow for this test.

## Dependencies
- imports: pub use crate::internal_impl::documented as foo, pub use crate::internal_impl::undocumented1 as bar, pub use crate::internal_impl::{documented, undocumented2}, pub use crate::internal_impl::globbed::*
- extern crates/items: pub extern crate missing_docs
- feature gates: associated_type_defaults, extern_types, trait_alias
- aux-build: missing_docs.rs

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.
- Uses an auxiliary crate declared in the source directives, so the test also covers cross-crate lint behavior.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change

## Test/Build Signals
- UI directives: //@ aux-build:missing_docs.rs
- Expected diagnostics: ERROR=25
