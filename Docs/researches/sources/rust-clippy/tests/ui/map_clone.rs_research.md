# Research: sources/rust-clippy/tests/ui/map_clone.rs
## Purpose
This listed Clippy UI source is a focused regression test for iterator `map` closures that clone or copy items. It is 161 lines long and exercises `map_clone` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_clone`.
- Top-level functions include `main`.
- Structs: `Foo`.
- The examples rely on method calls such as `as_ref`, `borrow`, `clone`, `collect`, `into_iter`, `iter`, `map` and associated calls such as `Arc::downgrade`, `Arc::new`, `Box::new`, `Clone::clone`, `Rc::downgrade`, `Rc::new`, `RefCell::new`, `String::clone`, and 4 more.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers loop constructs so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::map_clone)]`
Imports/extern crates used by the examples:
- `use std::rc::Rc;`
- `use std::cell::RefCell;`
- `use std::rc::{Rc, Weak as RcWeak};`
- `use std::sync::{Arc, Weak as ArcWeak};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_clone.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 15 expected diagnostic marker(s), primarily for `map_clone`.
- Local declaration count: 2 parsed declarations and 15 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
