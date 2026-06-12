# Research: sources/rust/tests/ui/force-inlining/asm.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `asm.rs` narrows the scenario to `asm`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `instruction_set_a32`, `instruction_set_t32`, `instruction_set_default`, `inline_always_and_using_inline_asm`, `t32`, `default`.
- macros: `asm`.
- The test also depends on nightly-only surface area through `rustc_attrs`, `no_core`, `lang_items`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib --target thumbv4t-none-eabi`.
- feature gates: `rustc_attrs`, `no_core`, `lang_items`.
- extern crates: `minicore`.
- imports: `minicore::*`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `add-minicore`; `build-fail`; `compile-flags: --crate-type=lib --target thumbv4t-none-eabi`; `needs-llvm-components: arm`; `ignore-backends: gcc`.
- inline expectations define 4 diagnostic marker(s), including `ERROR `instruction_set_a32` could not be inlined into `t32` but is required to be inlined`; `ERROR `inline_always_and_using_inline_asm` could not be inlined into `t32` but is required to be inlined`; `ERROR `instruction_set_a32` could not be inlined into `default` but is required to be inlined`; `ERROR `instruction_set_t32` could not be inlined into `default` but is required to be inlined`.
- crate attributes observed: `crate_type = "lib"`, `feature(rustc_attrs)`, `feature(no_core, lang_items)`, `no_core`.
