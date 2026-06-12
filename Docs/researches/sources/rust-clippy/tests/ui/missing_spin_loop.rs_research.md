# Research: sources/rust-clippy/tests/ui/missing_spin_loop.rs
## Purpose
This listed Clippy UI source is a focused regression test for busy-wait loops that should call `spin_loop`. It is 33 lines long and exercises `missing_spin_loop` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `missing_spin_loop`.
- Top-level functions include `main`.
- The examples rely on method calls such as `compare_exchange`, `load` and associated calls such as `AtomicBool::new`, `std::hint::spin_loop`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::missing_spin_loop)]`
- `#![allow(clippy::bool_comparison)]`
- `#![allow(unused_braces)]`
Imports/extern crates used by the examples:
- `use core::sync::atomic::{AtomicBool, Ordering};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/missing_spin_loop.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 6 expected diagnostic marker(s), primarily for `missing_spin_loop`.
- Local declaration count: 1 parsed declarations and 6 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
