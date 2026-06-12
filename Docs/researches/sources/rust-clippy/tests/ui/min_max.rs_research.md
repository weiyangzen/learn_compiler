# Research: sources/rust-clippy/tests/ui/min_max.rs
## Purpose
This listed Clippy UI source is a focused regression test for nested `min`/`max` expressions with constant outcomes. It is 81 lines long and exercises `min_max` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `min_max`.
- Top-level functions include `min`, `max`, `main`.
- Structs: `NotOrd`.
- Impl blocks cover `NotOrd`.
- The examples rely on method calls such as `max`, `min`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. It deliberately covers const contexts so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::manual_clamp)]`
Imports/extern crates used by the examples:
- `use std::cmp::{max as my_max, max, min as my_min, min};`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/min_max.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 13 expected diagnostic marker(s), primarily for `min_max`.
- Local declaration count: 5 parsed declarations and 13 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
