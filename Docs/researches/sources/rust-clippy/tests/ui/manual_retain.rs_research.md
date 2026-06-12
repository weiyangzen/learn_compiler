# Research: sources/rust-clippy/tests/ui/manual_retain.rs

## Purpose
This Rust UI fixture validates Clippy `manual_retain` behavior. It is intentionally shaped as a compact crate that exercises filter/collect or drain patterns that should use retain. The file contains 340 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: BinaryHeap, BTreeMap/Set, HashMap/Set, String, Vec, VecDeque, closure captures, clones, and MSRV gates. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `fn main() {}`
- `fn binary_heap_retain() {`
- `fn btree_map_retain() {`
- `fn btree_set_retain() {`
- `fn hash_map_retain() {`
- `fn hash_set_retain() {`
- `fn string_retain() {`
- `fn vec_retain() {`
- `fn vec_deque_retain() {`
- `fn _msrv_169() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking.

## Dependencies
Dependencies and harness directives include:
- `use std::collections::{BTreeMap, BTreeSet, BinaryHeap, HashMap, HashSet, VecDeque}`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_retain`, `needless_borrowed_reference`, `redundant_clone`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_retain)]`
- `#![allow(unused, clippy::needless_borrowed_reference, clippy::redundant_clone)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
- `allow/expect attributes`
