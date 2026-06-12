# Research: sources/rust/tests/ui/entry-point/main-with-lifetime-param.rs

## Purpose
This UI test validates Rust entry point discovery, imported `main` handling, allowed signatures, and diagnostics for invalid main functions. The file-specific focus is `main-with-lifetime-param.rs` (main with lifetime param). It carries expected diagnostics such as `ERROR `main` function is not allowed to have generic parameters [E0131]`.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Expected diagnostics: `ERROR `main` function is not allowed to have generic parameters [E0131]`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates resolver entry-point discovery, item import visibility, main signature validation, crate type handling, and codegen/run-pass checks.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- entry-point detection can be affected by resolver imports, crate type, and signature validation order.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- The source has 4 line(s), so review should focus on the local regression rather than broad project behavior.
