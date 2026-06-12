# Research: sources/rust/tests/ui/lang-items/start_lang_item_with_target_feature.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `start_lang_item_with_target_feature` under check-fail and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `start`
- function `main`
- trait `Copy`
- trait `PointeeSized`
- trait `MetaSized`
- trait `Sized`
- Feature gates: `lang_items`, `no_core`.
- Crate-level attributes/directives in code: `#![feature(lang_items, no_core)]`, `#![no_core]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include language item definition. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `only-x86_64`; `check-fail`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `check-fail`.
- Representative expected errors: `//~^ ERROR `start` lang item function is not allowed to have `#[target_feature]``.
- Source size: 26 lines, 527 bytes; report generated from this file only.
