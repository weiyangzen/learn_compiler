# Research: sources/rust-clippy/tests/ui/macro_use_imports.rs

## Purpose
This Rust UI fixture validates Clippy `macro_use_imports` behavior. It is intentionally shaped as a compact crate that exercises replacing #[macro_use] extern crate usage with explicit macro imports. The file contains 51 lines and uses inline UI expectation comments to bind diagnostics to specific source constructs.

## Important APIs/Data Structures
Important source items are the fixture-only APIs and data structures used to trigger or suppress the lint: auxiliary macro crates, macro_rules, nested macro modules, derive/proc macros, aliases, and expected lint output. These are not reusable library APIs; they are semantic probes for Clippy. The most relevant declarations seen in the file are:
- `struct Test;`
- `fn test() {`
- `fn main() {}`


## Control Flow
The control flow is fixture-oriented rather than application-oriented. `main` drives many of the expression-level lint cases and keeps otherwise unused examples reachable enough for UI checking; macro-expanded code checks whether diagnostics are emitted or suppressed according to span provenance.

## Dependencies
Dependencies and harness directives include:
- `use mac`
- `use mini_mac`
- `use mac::inner`
- `use mac::inner::nested`
- `use a as b`
- `//@aux-build:macro_rules.rs`
- `//@aux-build:macro_use_helper.rs`
- `//@aux-build:proc_macro_derive.rs`
- `//@ignore-bitwidth: 32`


## Integration Points
The integration point is Clippy's compiletest UI suite under `sources/rust-clippy/tests/ui`. The crate-level lint attributes select the lint under test, while `//~` annotations, `//@` directives, and revision annotations express expected stderr, rustfix, feature, or platform behavior. The fixture should remain self-contained and should not depend on broader project state beyond any listed `aux-build` crates.

## Risks
Key risks: moving examples can desynchronize `//~` expectation comments from emitted diagnostics; diagnostics depend on target pointer width or normalized byte-size output; macro span handling is part of the contract, so simplifying macro calls can change lint behavior.

## Test/Build Signals
Test/build signals are the Clippy UI annotations and crate attributes. Lints referenced in the file include `single_component_path_imports`, `macro_use_imports`. The harness should compile the fixture, compare emitted diagnostics to `.stderr` expectations where present, and honor directives such as no-rustfix, check-pass, revisions, aux-build, bitwidth ignores, and stderr normalization. A useful local validation target would be the Clippy UI test for this path rather than a standalone binary run.

## Fixture Markers
Crate and harness markers observed near the top of the file:
- `//@aux-build:macro_rules.rs`
- `//@aux-build:macro_use_helper.rs`
- `//@aux-build:proc_macro_derive.rs`
- `//@ignore-bitwidth: 32`
- `#![allow(unused_imports, unreachable_code, unused_variables, dead_code, unused_attributes)]`
- `#![allow(clippy::single_component_path_imports)]`
- `#![warn(clippy::macro_use_imports)]`

Additional source patterns detected:
- `lint expectation comments`
- `auxiliary test crates`
- `macro expansion coverage`
- `allow/expect attributes`
