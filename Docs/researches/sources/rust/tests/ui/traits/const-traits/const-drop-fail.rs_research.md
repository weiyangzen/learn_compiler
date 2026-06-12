# Research: sources/rust/tests/ui/traits/const-traits/const-drop-fail.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-drop-fail` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, const_destruct`.

## Important APIs/Data Structures
- declared items include `struct NonTrivialDrop`, `impl Drop`, `fn drop`, `struct ConstImplWithDropGlue`, `impl const`, `fn drop`, `fn check`, `const _`, `fn main`.
- unstable features: `const_trait_impl`, `const_destruct`.
- imports/crates: `use std::marker::{Destruct, PhantomData};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 3 compiler error site(s).

## Dependencies
- harness directives: `[new_precise] compile-flags: -Znext-solver`; `[new_stock] compile-flags: -Znext-solver`; `revisions: new_stock old_stock new_precise old_precise`; `ignore-backends: gcc`.
- source imports/crates: `use std::marker::{Destruct, PhantomData};`.
- feature gates: `const_trait_impl`, `const_destruct`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `[new_precise] compile-flags: -Znext-solver`; `[new_stock] compile-flags: -Znext-solver`; `revisions: new_stock old_stock new_precise old_precise`; `ignore-backends: gcc`.
- expected diagnostics: ERROR=3.
- diagnostic examples: `ERROR: : `NonTrivialDrop` does not implement `[const] Destruct``; `ERROR: the trait bound `NonTrivialDrop: const Destruct` is not satisfied`; `ERROR: the trait bound `NonTrivialDrop: const Destruct` is not satisfied`.
- Source size: 41 line(s); this report was generated from the listed source file only.
