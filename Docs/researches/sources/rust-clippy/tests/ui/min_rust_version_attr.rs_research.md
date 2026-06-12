# Research: sources/rust-clippy/tests/ui/min_rust_version_attr.rs
## Purpose
This listed Clippy UI source is a focused regression test for valid `clippy::msrv` attribute handling. It is 68 lines long and exercises `approx_constant` through small Rust examples rather than production APIs. Positive examples are marked with inline `//~` expectations, while nearby negative examples document cases the lint must leave unchanged.

## Important APIs/Data Structures
- Target lint signal(s): `approx_constant`.
- Top-level functions include `main`, `just_under_msrv`, `meets_msrv`, `just_above_msrv`, `no_patch_under`, `no_patch_meets`, `inner_attr_under`, `inner_attr_meets`, and 3 more.
- Modules: `m`, `a`.

## Control Flow
The test entry point is `main`, which sequences independent lint examples so the UI harness can compare all emitted diagnostics in one compile. Expected-warning comments sit immediately on or near the triggering expression, making span placement part of the behavior under test.

## Dependencies
Crate attributes/directives visible in this file:
- `#![allow(clippy::redundant_clone)]`
- `#![feature(custom_inner_attributes)]`
- The examples rely only on prelude/core language items unless noted by attributes or fully qualified paths.
- MSRV attributes present: `1.42`, `1.42.0`, `1.43`, `1.43.0`, `1.44.0`.

## Integration Points
This file integrates with Clippy's UI-test runner as `tests/ui/min_rust_version_attr.rs` inside the vendored `sources/rust-clippy` tree. The runner compiles the source, enables the declared lint levels, and compares emitted diagnostics against inline annotations and the corresponding UI expectations. It should remain independent from unrelated project files; this report is based only on the listed source file.

## Risks
- MSRV gates are explicitly tested, so changing stabilization thresholds can flip expected diagnostics.
- Because this is a UI test, seemingly cosmetic edits can change spans, applicability, or expected diagnostic wording.

## Test/Build Signals
- No explicit compile directive is present, so this follows the default Clippy UI-test compile-and-compare flow.
- Inline `//~` annotations assert 6 expected diagnostic marker(s), primarily for `approx_constant`.
- Local declaration count: 13 parsed declarations and 6 inline diagnostic marker(s), useful as a quick sanity check when updating expectations.
