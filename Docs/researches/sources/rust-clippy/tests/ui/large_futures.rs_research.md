# Research: sources/rust-clippy/tests/ui/large_futures.rs

## Purpose
This Rust UI fixture validates Clippy `large_futures` behavior. It is intentionally shaped as a compact crate that exercises async state-machine size detection when futures capture large arguments or locals. The file contains 75 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: async functions, manually returned impl Future values, await chains, and macro-expanded async blocks. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `async fn big_fut(_arg: [u8; 1024 * 16]) {}`
- `async fn wait() {`
- `async fn calls_fut(fut: impl std::future::Future<Output = ()>) {`
- `pub async fn test() {`
- `pub fn foo() -> impl std::future::Future<Output = ()> {`
- `pub async fn lines() {`
- `pub async fn macro_expn() {`
- `fn main() {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; async functions or async blocks are included so the lint sees lowered Future/state-machine contexts; if/else expressions encode both lint-positive idioms and safe counterexamples; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- Only the Rust standard/core prelude and Clippy UI harness behavior are required.


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `future_not_send`, `manual_async_fn`, `never_loop`, `uninlined_format_args`, `large_futures`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![allow(`
- `#![warn(clippy::large_futures)]`

Additional source patterns detected:
- `lint expectation comments`
- `macro expansion coverage`
- `allow/expect attributes`
