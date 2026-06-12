# Research: sources/rust/tests/ui/traits/const-traits/const-trait-impl-parameter-mismatch.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-trait-impl-parameter-mismatch` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, effects`.

## Important APIs/Data Structures
- declared items include `trait Main`, `fn compute`, `impl const`, `fn compute`, `trait Aux`, `impl const`, `fn main`, `const _`.
- unstable features: `const_trait_impl`, `effects`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: -Znext-solver`.
- feature gates: `const_trait_impl`, `effects`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Znext-solver`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: feature has been removed`; `ERROR: associated function `compute` has 0 type parameters but its trait declaration has 1 type parameter`.
- Source size: 30 line(s); this report was generated from the listed source file only.
