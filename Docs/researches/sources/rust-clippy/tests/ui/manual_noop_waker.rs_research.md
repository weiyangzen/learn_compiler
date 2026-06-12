# Research: sources/rust-clippy/tests/ui/manual_noop_waker.rs

## Purpose
This Rust UI fixture validates Clippy `manual_noop_waker` behavior. It is intentionally shaped as a compact crate that exercises manual no-op Wake implementations replaceable by noop_waker APIs. The file contains 65 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: Arc<Self> wake methods, custom wake traits, module shadowing, partial implementations, and std::task::Wake resolution. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct PartialWaker;`
- `impl Wake for PartialWaker {`
- `fn wake(self: Arc<Self>) {}`
- `struct MyWakerPartial;`
- `impl Wake for MyWakerPartial {`
- `fn wake(self: Arc<Self>) {}`
- `trait CustomWake {`
- `fn wake(self);`
- `impl CustomWake for () {`
- `fn wake(self) {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use std::sync::Arc`
- `use std::task::Wake`
- `use std::sync::Arc`
- `use std::sync::Arc`
- `use std::task::Wake`
- `use std::sync::Arc`
- `use std::task::Wake`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; MSRV comments mean lint availability and suggestions are version-sensitive.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `manual_noop_waker`, `msrv`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![warn(clippy::manual_noop_waker)]`

Additional source patterns detected:
- `lint expectation comments`
- `MSRV configuration comments`
