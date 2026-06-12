# Research: sources/rust/tests/ui/traits/const-traits/partial/no-const-callers.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `no-const-callers` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, rustc_attrs`.

## Important APIs/Data Structures
- declared items include `trait A`, `fn a`, `fn b`, `impl const`, `fn a`, `impl const`, `fn a`, `fn b`, `impl const`, `fn a`, `fn b`, `fn foo`, ....
- unstable features: `const_trait_impl`, `rustc_attrs`.
- notable attributes: `#[rustc_non_const_trait_method]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 5 compiler error site(s).

## Dependencies
- feature gates: `const_trait_impl`, `rustc_attrs`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=5.
- diagnostic examples: `ERROR: : cannot call non-const function`; `ERROR: : cannot call non-const associated function`; `ERROR: : cannot call non-const associated function`; `ERROR: : cannot call non-const associated function`; `ERROR: : cannot call non-const associated function`.
- Source size: 39 line(s); this report was generated from the listed source file only.
