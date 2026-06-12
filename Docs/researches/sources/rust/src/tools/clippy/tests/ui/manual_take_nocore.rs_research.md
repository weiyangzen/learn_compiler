# Research: sources/rust/src/tools/clippy/tests/ui/manual_take_nocore.rs
## Purpose
This Rust source is a Clippy UI test that checks `mem::replace`-style option/default extraction patterns that should use `mem::take` when available. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_take_nocore.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 38 lines and 0 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_take`, `missing_safety_doc`.
- Crate attributes/directives: `feature(no_core, lang_items); no_core; allow(clippy::missing_safety_doc); warn(clippy::manual_take)`.
- Local definitions: trait `PointeeSized`, trait `MetaSized`, trait `Sized`, trait `Copy`, trait `Freeze`, fn `start`, fn `main`.
- Notable APIs and syntax under test: `take`, `unsafe`.

## Control Flow
- Execution is organized around fn `start`, fn `main`.
- Local types (trait `PointeeSized`, trait `MetaSized`, trait `Sized`, trait `Copy`, trait `Freeze`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- There are no inline `//~` diagnostics; this is likely a check-pass, auxiliary, or stderr-driven fixture where successful compilation is the signal.

## Dependencies
- compiled as `no_core`.
- requires feature gates: no_core, lang_items.
- Compiletest directives present in the file: `//@ check-pass`.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_take`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The no-core setup verifies lint behavior when even core prelude assumptions are unavailable.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_take_nocore.rs` to this document directly.

## Risks
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.
- Environment attributes constrain available paths; replacing `core` with `std` or adding prelude assumptions can break the fixture.

## Test/Build Signals
- `//@check-pass` indicates the expected signal is successful compilation without unexpected diagnostics.
- The primary build signal is that the UI harness accepts this `manual_take` fixture without unexpected diagnostics.
