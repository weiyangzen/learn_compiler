# Research: sources/rust/src/tools/clippy/tests/ui/must_use_candidates.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `must_use_candidate` lint through focused positive and negative UI cases for must use candidate behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/must_use_candidates.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 116 lines and 7 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `must_use_candidate`, `redundant_allocation`, `needless_pass_by_ref_mut`.
- Crate attributes/directives: `feature(never_type); allow( unused_mut, clippy::redundant_allocation, clippy::needless_pass_by_ref_mut, static_mut_refs ); warn(clippy::must_use_candidate)`.
- Local definitions: struct `MyAtomic`, struct `MyPure`, trait `MyPureTrait`, fn `pure`, fn `inherent_pure`, fn `trait_pure`, fn `trait_impl_pure`, fn `without_result`, fn `impure_primitive`, fn `with_callback`, fn `with_marker`, fn `quoth_the_raven`, fn `atomics`, fn `rcd`, fn `rcmut`, fn `arcd`, fn `inner_types`, fn `mutates_static`, and 4 more.
- Notable APIs and syntax under test: `todo!`, `Atomic`, `unsafe`, `Result`.

## Control Flow
- Execution is organized around fn `pure`, fn `inherent_pure`, fn `trait_pure`, fn `trait_impl_pure`, fn `without_result`, fn `impure_primitive`, fn `with_callback`, fn `with_marker`, fn `quoth_the_raven`, fn `atomics` and 9 more functions.
- Local types (struct `MyAtomic`, struct `MyPure`, trait `MyPureTrait`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `7` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::rc::Rc, std::sync::Arc, std::sync::atomic::{AtomicBool, Ordering}.
- requires feature gates: never_type.

## Integration Points
- Integrated as a Clippy UI fixture for `must_use_candidate`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/must_use_candidates.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `must_use_candidate` diagnostics at 7 annotated location(s).
