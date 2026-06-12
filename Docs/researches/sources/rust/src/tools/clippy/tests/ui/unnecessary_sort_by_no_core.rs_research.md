# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_sort_by_no_core.rs

## Purpose
Clippy UI regression fixture for `unnecessary_sort_by`, focused on `no_core` behavior. The file is 26 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unnecessary_sort_by`.
- Crate attributes/directives include: `feature(no_core)`, `no_std`, `no_core`, `@check-pass`.
- Functions: `issue_11524`, `issue_11524_2`.
- Types and traits: none declared in this file.
- Modules/macros: none declared in this file.
- Method-call surface under test includes: `sort_by_key`, `sort_by`, `cmp`.
- Macro-call surface includes: `vec`.

## Control flow
helper functions such as `issue_11524`, `issue_11524_2` isolate individual cases.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `alloc`
- `core`
- `alloc::vec`
- `alloc::vec::Vec`
- `mycore::cmp::Ord as _`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.

## Risks
- Core/std availability is deliberately constrained, making dependency assumptions risky.

## Test/build signals
- Compiletest directives: `@check-pass`.
- No `//~` expected-diagnostic annotations appear in this file; the signal is successful compilation or harness-side behavior.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
