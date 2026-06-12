# Research: sources/rust-clippy/tests/ui/manual_take_nostd.rs
## Purpose
This listed Clippy UI source is a focused regression test for `manual_take` suggestions in a `no_std` crate where `core::mem::take` is expected. It is 22 lines long and exercises `manual_take` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `manual_take`.
- Top-level functions include `manual_mem_take_should_reference_core`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![no_std]`
- `#![warn(clippy::manual_take)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/manual_take_nostd.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Library path selection is sensitive because the test constrains availability of `std` and/or `core`.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 2 expected diagnostic marker(s), primarily for `manual_take`.
- Local declaration count: 1 parsed declarations and 2 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
