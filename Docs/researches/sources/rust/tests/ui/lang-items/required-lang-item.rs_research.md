# Research: sources/rust/tests/ui/lang-items/required-lang-item.rs

## Purpose
This file is a focused Rust compiler UI test in the lang item UI test area. It exercises `required-lang-item` under edition: 2018 and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `x`
- trait `Copy`
- trait `Sized`
- Feature gates: `lang_items`, `no_core`.
- Crate-level attributes/directives in code: `#![feature(lang_items, no_core)]`, `#![no_core]`, `#![no_main]`.

## Control Flow
The file defines helper functions or exported entry points that are type-checked by the UI harness; execution occurs only when the file is marked run-pass. Notable exercised operations include async lowering, language item definition. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `edition: 2018`

## Integration Points
- Rust UI harness directives: `edition: 2018`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition: 2018`.
- Representative expected errors: `async fn x() {} //~ ERROR requires `ResumeTy` lang_item`.
- Source size: 10 lines, 204 bytes; report generated from this file only.
