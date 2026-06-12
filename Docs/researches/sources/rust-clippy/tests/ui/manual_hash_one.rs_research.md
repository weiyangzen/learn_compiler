# Research: sources/rust-clippy/tests/ui/manual_hash_one.rs

## Purpose
This Rust UI fixture validates Clippy `manual_hash_one` behavior. It is intentionally shaped as a compact crate that exercises manual BuildHasher hasher creation plus hash/finish sequences. The file contains 93 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: BuildHasher, Hash, Hasher, reuse controls, borrowed/owned values, macro contexts, and MSRV gating for hash_one. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn returned(b: impl BuildHasher) -> u64 {`
- `fn unsized_receiver(b: impl BuildHasher, s: &str) {`
- `fn owned_value(b: impl BuildHasher, v: Vec<u32>) -> Vec<u32> {`
- `fn reused_hasher(b: impl BuildHasher) {`
- `fn reused_hasher_in_return(b: impl BuildHasher) -> u64 {`
- `fn no_hash(b: impl BuildHasher) {`
- `fn hash_twice(b: impl BuildHasher) {`
- `fn other_hasher(b: impl BuildHasher) {`
- `fn finish_then_hash(b: impl BuildHasher) {`
- `fn in_macro(b: impl BuildHasher) {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use std::hash::{BuildHasher, Hash, Hasher}`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_hash_one`, `needless_borrows_for_generic_args`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_hash_one)]`
- `#![allow(clippy::needless_borrows_for_generic_args)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `macro expansion coverage`
- `allow/expect attributes`
