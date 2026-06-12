# Research: sources/rust/src/tools/clippy/tests/ui/unnecessary_mut_passed.rs

## Purpose
Clippy UI regression fixture for `mut_mut` with supporting coverage for `unnecessary_mut_passed`, `needless_borrow`, `double_parens`. The file is 190 lines and is scoped as a compiletest fixture or test-maintenance helper, not production Clippy implementation code.

## Important APIs/data structures
- Primary lint/configuration names observed: `mut_mut`, `unnecessary_mut_passed`, `needless_borrow`, `double_parens`.
- Crate attributes/directives include: `allow(clippy::mut_mut)`.
- Functions: `takes_ref`, `takes_refmut`, `takes_ref_ref`, `takes_refmut_ref`, `takes_ref_refmut`, `takes_refmut_refmut`, `takes_raw_const`, `takes_raw_mut`, `f`, `takes_nothing`, `main`, `raw_ptrs`, and 1 more.
- Types and traits: `MyStruct`.
- Modules/macros: `issue11268`, `x`.
- Method-call surface under test includes: `takes_ref`, `takes_ref_ref`, `takes_ref_refmut`, `takes_raw_const`, `takes_refmut`, `takes_refmut_ref`, `takes_refmut_refmut`, `takes_raw_mut`, `takes_nothing`.
- Macro-call surface includes: `macro_rules`, `x`.

## Control flow
`main` acts as the compile-time driver that instantiates lint-positive and lint-negative examples; helper functions such as `takes_ref`, `takes_refmut`, `takes_ref_ref`, `takes_refmut_ref`, `takes_ref_refmut`, and 7 more isolate individual cases; modules `issue11268` group issue regressions or special environments; macros `x` exercise expansion/span handling.

## Dependencies
The fixture uses only prelude/core language constructs unless individual examples introduce fully qualified paths inline.

## Integration points
- Integrated through Clippy's UI compiletest suite under `src/tools/clippy/tests/ui`.
- The `#![warn]`, `#![deny]`, `#![allow]`, and `//~` annotations define the expected lint surface and diagnostic locations.
- Macro expansion and span provenance are explicit integration points for diagnostic placement.

## Risks
- The main risk is overfitting the lint to these examples while missing nearby syntactic variants.

## Test/build signals
- Expected diagnostics are encoded with 18 `//~` annotations.
- It is consumed by Clippy's UI compiletest harness, which compares emitted diagnostics against checked-in references.
