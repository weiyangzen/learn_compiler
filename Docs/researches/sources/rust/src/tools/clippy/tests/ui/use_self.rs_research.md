# Research: sources/rust/src/tools/clippy/tests/ui/use_self.rs

## Purpose
Clippy UI regression fixture for `use_self` with supporting coverage for `should_implement_trait`, `upper_case_acronyms`, `from_over_into`. The file is 796 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `use_self`, `should_implement_trait`, `upper_case_acronyms`, `from_over_into`, `self_named_constructors`, `needless_lifetimes`, `missing_transmute_annotations`, `no_effect`, `msrv`, `dead_code`, and 2 more.
- Crate attributes/directives include: `warn(clippy::use_self)`, `allow(dead_code, unreachable_code)`, `allow(incomplete_features)`, `feature(adt_const_params)`, `feature(unsized_const_params)`, `@aux-build:proc_macro_derive.rs`.
- Functions: `main`, `new`, `test`, `default`, `foo`, `bar`, `clone`, `eq`, `f`, `to_bytes`, `bad`, `good`, and 22 more.
- Types and traits: `Foo`, `TS`, `A`, `Bar`, `B`, `TestStruct`, `S`, `Error`, `X`, `C`, `MyStruct`, `S2`, and 13 more.
- Modules/macros: `use_self`, `better`, `lifetimes`, `issue2894`, `existential`, `tuple_structs`, `macros`, `nesting`, `issue3410`, `rustfix`, `nested`, `issue3567`, and 24 more.
- Method-call surface under test includes: `iter`, `into_iter`, `map`, `collect`.
- Macro-call surface includes: `vec`, `macro_rules`, `use_self_expand`, `unimplemented`, `todo`, `macro_inner_item`, `thread_local`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `new`, `test`, `default`, `foo`, `bar`, and 28 more isolate individual cases; modules `use_self`, `better`, `lifetimes`, `issue2894`, `existential`, and 29 more group issue regressions or special environments; macros `use_self_expand`, `macro_inner_item` exercise expansion/span handling.

## Dependencies
This file depends on the following in-file imports, extern crates, or compiletest aux builds:
- `proc_macro_derive`
- `proc_macro_derive.rs`

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Compiletest header directives alter harness behavior for this fixture, such as aux builds, rustfix, revisions, or edition selection.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- Macro/proc-macro spans are part of the contract, so changes to expansion hygiene can shift diagnostics.
- MSRV-gated cases require stable version thresholds in the lint implementation.
- Unsafe-code examples must preserve safety-comment/doc placement and should not be simplified away.
- Broad fixture coverage means small source edits can affect many expected diagnostic spans.

## Test/build signals
- Compiletest directives: `@aux-build:proc_macro_derive.rs`.
- Expected diagnostics are encoded with 42 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
