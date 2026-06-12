# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_sort_by.rs

## Purpose
Clippy UI regression fixture for `stable_sort_primitive` with supporting coverage for `useless_vec`. The file is 171 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `stable_sort_primitive`, `useless_vec`.
- Crate attributes/directives include: `allow(clippy::stable_sort_primitive, clippy::useless_vec)`.
- Functions: `unnecessary_sort_by`, `id`, `name`, `wrapped`, `test`, `main`, `issue16405`, `issue16348`.
- Types and traits: `Test`, `Wrapper`, `Item`, `Foo`, `Baz`.
- Modules/macros: `issue_5754`, `issue_6001`.
- Method-call surface under test includes: `sort_by`, `cmp`, `sort_unstable_by`, `abs`, `name`, `wrapped`, `clone`, `to_string`.
- Macro-call surface includes: `vec`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `unnecessary_sort_by`, `id`, `name`, `wrapped`, `test`, and 2 more isolate individual cases; modules `issue_5754`, `issue_6001` group issue regressions or special environments.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `std::cell::Ref`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 22 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
