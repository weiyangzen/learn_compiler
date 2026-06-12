# Research: sources/rust-clippy/tests/ui/map_with_unused_argument_over_ranges_nostd.rs
## Purpose
This listed Clippy UI source is a focused regression test for range iterator unused-argument mapping in `no_std`. It is 9 lines long and exercises `map_with_unused_argument_over_ranges` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `map_with_unused_argument_over_ranges`.
- Top-level functions include `nostd`.
- The examples rely on method calls such as `collect`, `map`.

## Control Flow
The file is organized as independent functions/modules rather than a runtime scenario; the UI harness compiles it and checks diagnostics statically. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![warn(clippy::map_with_unused_argument_over_ranges)]`
- `#![no_std]`
Imports/extern crates used by the examples:
- `extern crate alloc;`
- `use alloc::vec::Vec;`

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/map_with_unused_argument_over_ranges_nostd.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- Library path selection is sensitive because the test constrains availability of `std` and/or `core`.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 1 expected diagnostic marker(s), primarily for `map_with_unused_argument_over_ranges`.
- Local declaration count: 1 parsed declarations and 1 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
