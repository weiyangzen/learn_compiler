# Research: sources/rust/tests/ui/traits/const-traits/const-trait-async-assoc-fn.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-trait-async-assoc-fn` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait Tr`, `fn ft1`, `trait Tr2`, `fn f`, `impl const`, `fn f`, `fn main`.
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `edition: 2021`.
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `edition: 2021`.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: async functions are not allowed in `const` traits`; `ERROR: async functions are not allowed in `const` trait impls`.
- Source size: 18 line(s); this report was generated from the listed source file only.
