# Research: sources/rust/src/tools/clippy/tests/ui/unused_self.rs

## Purpose
Clippy UI regression fixture for `unused_self` with supporting coverage for `boxed_local`, `fn_params_excessive_bools`, `collapsible_if`. The file is 177 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `unused_self`, `boxed_local`, `fn_params_excessive_bools`, `collapsible_if`.
- Crate attributes/directives include: `warn(clippy::unused_self)`, `allow(clippy::boxed_local, clippy::fn_params_excessive_bools)`.
- Functions: `unused_self_move`, `unused_self_ref`, `unused_self_mut_ref`, `unused_self_pin_ref`, `unused_self_pin_mut_ref`, `unused_self_pin_nested`, `unused_self_box`, `unused_with_other_used_args`, `unused_self_class_method`, `static_method`, `some_fn`, `unused_self_todo`, and 13 more.
- Types and traits: `A`, `B`, `C`, `D`, `E`, `B`.
- Modules/macros: `unused_self`, `unused_self_allow`, `used_self`, `not_applicable`.
- Method-call surface under test includes: `used_self_ref`, `foo`.
- Macro-call surface includes: `todo`, `write`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `unused_self_move`, `unused_self_ref`, `unused_self_mut_ref`, `unused_self_pin_ref`, `unused_self_pin_mut_ref`, and 19 more isolate individual cases; modules `unused_self`, `unused_self_allow`, `used_self`, `not_applicable` group issue regressions or special environments.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.

## Risks
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Expected diagnostics are encoded with 9 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
