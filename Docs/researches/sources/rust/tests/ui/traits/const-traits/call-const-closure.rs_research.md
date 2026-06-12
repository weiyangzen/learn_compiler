# Research: sources/rust/tests/ui/traits/const-traits/call-const-closure.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `call-const-closure` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, const_closures`.

## Important APIs/Data Structures
- declared items include `trait Bar`, `fn foo`, `impl Bar`, `fn foo`, `const FOO`, `fn main`.
- unstable features: `const_trait_impl`, `const_closures`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `[next] compile-flags: -Znext-solver`; `revisions: next old`; `edition:2021`.
- feature gates: `const_trait_impl`, `const_closures`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `[next] compile-flags: -Znext-solver`; `revisions: next old`; `edition:2021`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: the trait bound `(): [const] Bar` is not satisfied`.
- Source size: 20 line(s); this report was generated from the listed source file only.
