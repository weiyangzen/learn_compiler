# Research: sources/rust-clippy/tests/ui/linkedlist.rs

## Purpose
This Rust UI fixture validates Clippy `linkedlist` behavior. It is intentionally shaped as a compact crate that exercises discouraging LinkedList in exposed APIs. The file contains 62 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: trait methods, impls, structs, public/private functions, return types, locals, associated type defaults, and alloc path imports. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `trait Foo {`
- `fn foo(_: LinkedList<u8>);`
- `impl Foo for LinkedList<u8> {`
- `fn foo(_: LinkedList<u8>) {}`
- `pub struct Bar {`
- `impl Bar {`
- `fn foo(_: LinkedList<u8>) {}`
- `fn test(my_favorite_linked_list: LinkedList<u8>) {}`
- `fn test_ret() -> Option<LinkedList<u8>> {`
- `fn test_local_not_linted() {`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; loops are used where iterator or control-flow lints must distinguish manual patterns from valid imperative code.

## Dependencies
Dependencies and harness directives include:
- `use alloc::collections::linked_list::LinkedList`
- `#![feature(associated_type_defaults)]`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; nightly feature gates make the fixture sensitive to compiler feature stabilization or renaming.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `linkedlist`, `needless_pass_by_value`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `#![feature(associated_type_defaults)]`
- `#![warn(clippy::linkedlist)]`
- `#![allow(unused, dead_code, clippy::needless_pass_by_value)]`

Additional source patterns detected:
- `lint expectation comments`
- `feature gates`
- `auxiliary test crates`
- `allow/expect attributes`
