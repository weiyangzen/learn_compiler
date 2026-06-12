# Research: sources/rust/tests/ui/traits/const-traits/conditionally-const-invalid-places.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `conditionally-const-invalid-places` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `trait Trait`, `fn non_const_function`, `struct Struct`, `struct TupleStruct`, `struct UnitStruct`, `enum Enum`, `union Union`, `type Type`, `const CONSTANT`, `trait NonConstTrait`, `type Type`, `fn non_const_function`, ....
- unstable features: `const_trait_impl`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 30 compiler error site(s).

## Dependencies
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=30.
- diagnostic examples: `ERROR: `[const]` is not allowed`; `ERROR: `[const]` is not allowed here`; `ERROR: `[const]` is not allowed here`; `ERROR: `[const]` is not allowed here`; `ERROR: parameter `T` is never used`.
- Source size: 60 line(s); this report was generated from the listed source file only.
