# Research: sources/rust/tests/ui/traits/const-traits/const-default-method-bodies.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-default-method-bodies` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait ConstDefaultFn`, `fn b`, `fn a`, `struct NonConstImpl`, `struct ConstImpl`, `impl ConstDefaultFn`, `fn b`, `impl const`, `fn b`, `fn test`, `fn main`.
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: -Znext-solver`.
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Znext-solver`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: the trait bound `NonConstImpl: [const] ConstDefaultFn` is not satisfied`.
- Source size: 29 line(s); this report was generated from the listed source file only.
