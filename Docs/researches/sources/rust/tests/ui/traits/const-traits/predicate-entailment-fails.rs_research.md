# Research: sources/rust/tests/ui/traits/const-traits/predicate-entailment-fails.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `predicate-entailment-fails` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait Bar`, `impl const`, `trait TildeConst`, `type Bar`, `fn foo`, `impl TildeConst`, `type Bar`, `fn foo`, `trait NeverConst`, `type Bar`, `fn foo`, `impl NeverConst`, ....
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 6 compiler error site(s).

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
- expected diagnostics: ERROR=6.
- diagnostic examples: `ERROR: impl has stricter requirements than trait`; `ERROR: impl has stricter requirements than trait`; `ERROR: impl has stricter requirements than trait`; `ERROR: impl has stricter requirements than trait`; `ERROR: impl has stricter requirements than trait`.
- Source size: 42 line(s); this report was generated from the listed source file only.
