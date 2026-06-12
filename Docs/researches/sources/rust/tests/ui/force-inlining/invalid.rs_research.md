# Research: sources/rust/tests/ui/force-inlining/invalid.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for `#[rustc_force_inline]` validation, feature gating, and cross-crate inlining behavior.
- The filename `invalid.rs` narrows the scenario to `invalid`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `forced1`, `forced2`, `forced3`, `forced4`, `foo`, `barqux`, `async_foo`, `main`.
- traits: `FooBaz`, `FooQux`.
- structs: `Qux`.
- enums: `Bar`.
- type aliases: `Y`, `Foo`.
- constants/statics: `_FOO`, `_BAR`, `X`, `Bar`.
- macros: `barqux`.
- The test also depends on nightly-only surface area through `extern_types`, `gen_blocks`, `rustc_attrs`, `stmt_expr_attributes`, `trait_alias`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch, closure calls, `extern` blocks, associated type projections, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `extern_types`, `gen_blocks`, `rustc_attrs`, `stmt_expr_attributes`, `trait_alias`.
- extern crates: `std`.
- imports: `std::collections::HashMap`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 36 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `edition: 2024`.
- inline expectations define 36 diagnostic marker(s), including `ERROR malformed `rustc_force_inline` attribute input`; `ERROR malformed `rustc_force_inline` attribute input`; `ERROR malformed `rustc_force_inline` attribute input`; `ERROR attribute cannot be used on`; `ERROR attribute cannot be used on`; `ERROR attribute cannot be used on`.
- crate attributes observed: `allow(internal_features, unused_imports, unused_macros)`, `feature(extern_types)`, `feature(gen_blocks)`, `feature(rustc_attrs)`, `feature(stmt_expr_attributes)`, `feature(trait_alias)`.
