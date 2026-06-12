# Research: sources/rust/tests/ui/traits/const-traits/overlap-const-with-nonconst.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `overlap-const-with-nonconst` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait Bar`, `impl <anonymous impl>`, `trait Foo`, `fn method`, `impl <anonymous impl>`, `impl <anonymous impl>`, `fn method`, `fn dispatch`, `fn main`, `const <anonymous impl>`.
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `revisions: spec min_spec`.
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `revisions: spec min_spec`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: conflicting implementations`.
- Source size: 35 line(s); this report was generated from the listed source file only.
