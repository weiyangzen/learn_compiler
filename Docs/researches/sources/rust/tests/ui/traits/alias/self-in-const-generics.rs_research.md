# Research: sources/rust/tests/ui/traits/alias/self-in-const-generics.rs

## Purpose
This source is a negative diagnostic coverage case for trait aliases, centered on `self-in-const-generics` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `generic_const_exprs, trait_alias`.

## Important APIs/Data Structures
- declared items include `trait Bar`, `trait BB`, `fn foo`, `fn main`.
- unstable features: `generic_const_exprs`, `trait_alias`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 1 compiler error site(s).

## Dependencies
- feature gates: `generic_const_exprs`, `trait_alias`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: the trait alias `BB` is not dyn compatible [E0038]`.
- Source size: 12 line(s); this report was generated from the listed source file only.
