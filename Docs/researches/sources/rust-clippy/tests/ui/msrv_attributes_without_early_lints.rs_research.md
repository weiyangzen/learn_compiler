# Research: sources/rust-clippy/tests/ui/msrv_attributes_without_early_lints.rs
## Purpose
This listed Clippy UI source is a focused regression test for MSRV attributes when early lints are absent. It is 14 lines long and exercises `ptr_as_ptr` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `ptr_as_ptr`.
- Top-level functions include `f`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::all, clippy::pedantic, clippy::restriction, clippy::nursery)]`
- `#![forbid(clippy::ptr_as_ptr)]`
Harness directives declared in the file:
- `//@check-pass`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.37`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/msrv_attributes_without_early_lints.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@check-pass`
- There are no inline diagnostic markers; the file is likely a check-pass or regression guard for absence of the lint.
- `check-pass` indicates successful compilation without diagnostics is the expected signal.
- Local declaration count: 1 parsed declarations and 0 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
