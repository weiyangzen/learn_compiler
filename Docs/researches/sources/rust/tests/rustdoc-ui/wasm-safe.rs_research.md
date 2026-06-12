# Research: sources/rust/tests/rustdoc-ui/wasm-safe.rs

## Purpose
This source is a rustdoc UI regression coverage test focused on wasm safe. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn foo`.
Attributes shape the test surface: `#[cfg(any(target_arch = "wasm32", doc))`, `#[target_feature(enable = "simd128")`.
Representative first code token: `#[cfg(any(target_arch = "wasm32", doc))]`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn foo`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc UI testing, compiletest directive parsing, and stderr/stdout golden files.

## Risks
Feature-gate state is intentionally part of the expected result and may require stderr updates when stabilization changes.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[cfg(any(target_arch = "wasm32", doc))`, `#[target_feature(enable = "simd128")`. The file has 5 lines, giving a compact UI-test surface for golden-output review.
