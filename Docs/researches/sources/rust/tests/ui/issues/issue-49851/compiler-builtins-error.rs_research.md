# Research: sources/rust/tests/ui/issues/issue-49851/compiler-builtins-error.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 49851, stored in the issue regression area. It exercises `compiler-builtins-error` under compile-flags: --target thumbv7em-none-eabihf and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `main`
- Crate-level attributes/directives in code: `#![deny(unsafe_code)]`, `#![deny(warnings)]`, `#![no_std]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include unsafe code path. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `extern crate cortex_m`
- `compile-flags: --target thumbv7em-none-eabihf`

## Integration Points
- Rust UI harness directives: `compile-flags: --target thumbv7em-none-eabihf`; `needs-llvm-components: arm`; `ignore-backends: gcc`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- Harness mode/directives: `compile-flags: --target thumbv7em-none-eabihf`.
- Representative expected errors: `//~ ERROR can't find crate for `core``.
- Source size: 12 lines, 235 bytes; report generated from this file only.
