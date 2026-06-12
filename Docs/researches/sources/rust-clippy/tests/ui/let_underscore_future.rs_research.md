# Research: sources/rust-clippy/tests/ui/let_underscore_future.rs

## Purpose
This Rust UI fixture validates Clippy `let_underscore_future` behavior. It is intentionally shaped as a compact crate that exercises discarded futures bound to underscore. The file contains 24 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: async function calls, custom impl Future constructors, mutable future references, and side-effect-only synchronous calls. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `async fn some_async_fn() {}`
- `fn sync_side_effects() {}`
- `fn custom() -> impl Future<Output = ()> {`
- `fn do_something_to_future(future: &mut impl Future<Output = ()>) {}`
- `fn main() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts.

## Dependencies
Dependencies and harness directives include:
- `use std::future::Future`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `let_underscore_future`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- No crate-level attributes or UI directives were detected.

Additional source patterns detected:
- `lint expectation comments`
