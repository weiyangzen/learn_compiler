# Research: sources/rust/src/tools/clippy/tests/ui/used_underscore_items.rs

## Purpose
Clippy UI regression fixture for `used_underscore_items` with supporting coverage for `unused`. The file is 82 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `used_underscore_items`, `unused`.
- Crate attributes/directives include: `allow(unused)`, `warn(clippy::used_underscore_items)`, `@aux-build:external_item.rs`.
- Functions: `_marco_foo`, `_method_call`, `_foo1`, `_foo2`, `_foo3`, `main`, `external_item_call`, `_exit`, `_f`.
- Types and traits: `_FooStruct`, `_FooStruct2`.
- Modules/macros: `a`, `b`, `c`, `macro_wrap_func`.
- Method-call surface under test includes: `_method_call`, `_foo`.
- Macro-call surface includes: `macro_rules`, `macro_wrap_func`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `_marco_foo`, `_method_call`, `_foo1`, `_foo2`, `_foo3`, and 3 more isolate individual cases; modules `a`, `b`, `c` group issue regressions or special environments; macros `macro_wrap_func` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `external_item`
- `external_item.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.

## Test/build signals
- Compiletest directives: `@aux-build:external_item.rs`.
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
