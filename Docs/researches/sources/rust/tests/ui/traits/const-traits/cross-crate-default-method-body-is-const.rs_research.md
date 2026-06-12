# Research: sources/rust/tests/ui/traits/const-traits/cross-crate-default-method-body-is-const.rs

## Purpose
This source is a successful type-check/build coverage case for const trait semantics, centered on `cross-crate-default-method-body-is-const` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `const _`, `fn main`.
- unstable features: `const_trait_impl`.
- imports/crates: `extern crate cross_crate;`, `use cross_crate::*;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- harness directives: `compile-flags: -Znext-solver`; `aux-build: cross-crate.rs`.
- source imports/crates: `extern crate cross_crate;`; `use cross_crate::*;`.
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `check-pass`; `compile-flags: -Znext-solver`; `aux-build: cross-crate.rs`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 18 line(s); this report was generated from the listed source file only.
