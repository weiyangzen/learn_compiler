# Research: sources/rust/src/tools/clippy/tests/ui/missing_const_for_fn/cant_be_const.rs
## Purpose
This Rust source is a Clippy UI test that checks functions and methods that can be promoted to `const fn` under feature and MSRV constraints. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_const_for_fn/cant_be_const.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 309 lines and 0 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_const_for_fn`.
- Crate attributes/directives: `warn(clippy::missing_const_for_fn); feature(type_alias_impl_trait)`.
- Local definitions: struct `Game`, struct `Foo`, struct `Point`, struct `A`, struct `B`, struct `F`, struct `Issue10617`, struct `Wrapper`, struct `Example`, struct `Stream`, struct `BucketSlotGuard`, struct `Wrap`, enum `A`, trait `Foo`, union `U`, fn `already_const`, fn `random`, fn `random_caller`, and 28 more.
- Notable APIs and syntax under test: `is_ascii`, `unsafe`, `Drop`, `Deref`, `DerefMut`.

## Control Flow
- Execution is organized around fn `already_const`, fn `random`, fn `random_caller`, fn `get_y`, fn `new`, fn `foo_is_copy`, fn `f`, fn `g`, fn `add`, fn `drop` and 21 more functions.
- Local types (struct `Game`, struct `Foo`, struct `Point`, struct `A`, struct `B`, struct `F`, struct `Issue10617`, struct `Wrapper`, struct `Example`, struct `Stream` and 5 more) provide receiver, trait, enum, or data-shape coverage for the lint.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- There are no inline `//~` diagnostics; this is likely a check-pass, auxiliary, or stderr-driven fixture where successful compilation is the signal.

## Dependencies
- uses explicit imports/crates: helper, proc_macros, proc_macros::with_span, std::ops::Add, std::ops::{Deref, DerefMut}, std::mem::ManuallyDrop, std::ops::{Deref, DerefMut}.
- depends on compiletest auxiliary crates: //@aux-build:helper.rs, //@aux-build:../auxiliary/proc_macros.rs.
- requires feature gates: type_alias_impl_trait.
- Compiletest directives present in the file: `//@ check-pass` | `//@aux-build:helper.rs` | `//@aux-build:../auxiliary/proc_macros.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_const_for_fn`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_const_for_fn/cant_be_const.rs` to this document directly.

## Risks
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `//@check-pass` indicates the expected signal is successful compilation without unexpected diagnostics.
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is that the UI harness accepts this `missing_const_for_fn` fixture without unexpected diagnostics.
