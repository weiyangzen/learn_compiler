# Research: sources/rust/tests/ui/traits/const-traits/mismatched_generic_args.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `mismatched-generic-args` and const trait bounds, const impls, const closures, and effect predicates. It enables `generic_const_exprs`.

## Important APIs/Data Structures
- declared items include `struct Dimension`, `struct Quantity`, `impl <anonymous impl>`, `fn add`, `fn main`.
- unstable features: `generic_const_exprs`.
- imports/crates: `use std::ops::Add;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 5 compiler error site(s).

## Dependencies
- source imports/crates: `use std::ops::Add;`.
- feature gates: `generic_const_exprs`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=5.
- diagnostic examples: `ERROR: : `Dimension` is forbidden as the type of a const generic parameter`; `ERROR: : trait takes at most 1 generic argument`; `ERROR: : `Dimension` is forbidden as the type of a const generic parameter`; `ERROR: : `Dimension` is forbidden as the type of a const generic parameter`; `ERROR: : cannot find value `y` in this scope`.
- Source size: 23 line(s); this report was generated from the listed source file only.
