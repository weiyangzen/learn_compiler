# Research: sources/rust-clippy/tests/ui/must_use_candidates.rs
## Purpose
This listed Clippy UI source is a focused regression test for public pure functions that should be `#[must_use]`. It is 115 lines long and exercises `must_use_candidate` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `must_use_candidate`.
- Top-level functions include `pure`, `inherent_pure`, `trait_pure`, `trait_impl_pure`, `without_result`, `impure_primitive`, `with_callback`, `with_marker`, and 10 more.
- Structs: `MyAtomic`, `MyPure`.
- Traits: `MyPureTrait`.
- Impl blocks cover `MyPure`, `MyPureTrait for MyPure`.
- The examples rely on method calls such as `load`, `trait_impl_pure`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs, unsafe blocks or unsafe functions so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![feature(never_type)]`
- `#![warn(clippy::must_use_candidate)]`
Imports/extern crates used by the examples:
- `use std::rc::Rc;`
- `use std::sync::Arc;`
- `use std::sync::atomic::{AtomicBool, Ordering};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/must_use_candidates.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Unsafe-code examples make type preservation and diagnostic span precision especially important.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 7 expected diagnostic marker(s), primarily for `must_use_candidate`.
- Local declaration count: 23 parsed declarations and 7 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
