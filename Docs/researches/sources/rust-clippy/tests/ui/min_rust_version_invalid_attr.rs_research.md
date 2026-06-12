# Research: sources/rust-clippy/tests/ui/min_rust_version_invalid_attr.rs
## Purpose
This listed Clippy UI source is a focused regression test for invalid `clippy::msrv` attribute diagnostics. It is 24 lines long and exercises `min_rust_version_invalid_attr` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `min_rust_version_invalid_attr`.
- Top-level functions include `main`, `outer_attr`.
- Modules: `multiple`, `foo`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![feature(custom_inner_attributes)]`
- `#![clippy::msrv = "invalid.version"]`
Harness directives declared in the file:
- `//@compile-flags: -Zdeduplicate-diagnostics=yes`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.0`, `1.0.0`, `1.10.1`, `1.40`, `=1.35.0`, `invalid.version`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/min_rust_version_invalid_attr.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. The harness directives alter that integration by requesting auxiliary crates, rustfix behavior, compile mode, or feature handling as declared above. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- Harness directive `//@compile-flags: -Zdeduplicate-diagnostics=yes`
- Inline `//~` annotations assert 4 expected diagnostic marker(s), primarily for `min_rust_version_invalid_attr`.
- Local declaration count: 4 parsed declarations and 4 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
