# Research: sources/rust-clippy/tests/ui/match_same_arms_non_exhaustive.rs
## Purpose
This listed Clippy UI source is a focused regression test for identical-arm matching around non-exhaustive enums. It is 74 lines long and exercises `match_same_arms` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `match_same_arms`.
- Top-level functions include `repeat`, `f`, `g`.
- Modules: `f`, `g`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. It deliberately covers branching and pattern matching so the lint is tested across different HIR shapes. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![feature(non_exhaustive_omitted_patterns_lint)]`
- `#![warn(clippy::match_same_arms)]`
- `#![no_main]`
Imports/extern crates used by the examples:
- `use std::sync::atomic::Ordering;`
- `use super::*;`
- `use super::*;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/match_same_arms_non_exhaustive.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- The main risk is over-broad lint matching: negative examples in the same file document cases that must stay silent.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 5 expected diagnostic marker(s), primarily for `match_same_arms`.
- Local declaration count: 5 parsed declarations and 5 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
