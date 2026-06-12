# Research: sources/rust/tests/ui/lang-items/lang-item-missing.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `lang-item-missing` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Test that a missing lang item (in this case `sized`) does not cause an ICE, see #17392..

## Important APIs/Data Structures
- function `main`
- Feature gates: `lang_items`, `no_core`.
- Crate-level attributes/directives in code: `#![feature(lang_items, no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `extern "C" fn main(_argc: i32, _argv: *const *const u8) -> i32 { //~ ERROR requires `sized` lang_item`.
- Source size: 11 lines, 282 bytes; report generated from this file only.
