# Research: sources/rust/tests/ui/traits/const-traits/const-closure-with-indestructible-indestructible.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-closure-with-indestructible-indestructible` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, const_closures, const_destruct`.

## Important APIs/Data Structures
- declared items include `fn i_need`, `fn main`, `const <anonymous impl>`.
- unstable features: `const_trait_impl`, `const_closures`, `const_destruct`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `revisions: next old`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`.
- feature gates: `const_trait_impl`, `const_closures`, `const_destruct`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `revisions: next old`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: the trait bound`.
- Source size: 15 line(s); this report was generated from the listed source file only.
