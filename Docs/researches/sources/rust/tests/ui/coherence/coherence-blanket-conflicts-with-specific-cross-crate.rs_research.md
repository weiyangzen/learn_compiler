# Research: sources/rust/tests/ui/coherence/coherence-blanket-conflicts-with-specific-cross-crate.rs

## Purpose
This source is a focused Rust UI regression for trait coherence, overlap, orphan checking, and impl selection diagnostics. It targets coherence blanket conflicts with specific cross crate, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `go`, `go_mut`, `main`. Types/traits: `MyThingy`. Impl blocks cover `Go for MyThingy`, `GoMut for MyThingy`. Compiler-facing constructs include `blanket impl conflicts`.

## Control Flow
The test enters through `main`; then registers trait or inherent impl candidates so coherence can check orphan coverage and overlap; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `go_trait::{Go,GoMut}`, `std::fmt::Debug`, `std::default::Default`. External crates: `go_trait`. Auxiliary builds: `go_trait.rs`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for trait coherence, overlap, orphan checking, and impl selection diagnostics. Compiletest directives steer the harness with `aux-build:go_trait.rs`. The auxiliary crate(s) must be built before this test so cross-crate metadata is available. Coherence integration points include orphan checking, overlap search, negative impl handling, and projection normalization.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Coherence results depend on normalization, orphan coverage, and overlap conservatism; small trait-solver changes may alter accepted impl sets or diagnostics.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s). Auxiliary artifacts `go_trait.rs` must build first.
