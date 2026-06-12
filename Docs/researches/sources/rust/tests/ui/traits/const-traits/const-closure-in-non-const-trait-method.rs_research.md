# Research: sources/rust/tests/ui/traits/const-traits/const-closure-in-non-const-trait-method.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-closure-in-non-const-trait-method` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_closures`.

## Important APIs/Data Structures
- declared items include `trait Tr`, `fn test`, `fn main`.
- unstable features: `const_closures`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- feature gates: `const_closures`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: functions in traits cannot be declared const`; `ERROR: cannot use `const` closures outside of const contexts`.
- Source size: 13 line(s); this report was generated from the listed source file only.
