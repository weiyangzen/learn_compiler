# Research: sources/rust/tests/ui/traits/const-traits/pattern-custom-partial-eq.rs

## Purpose
Ensure that a `const fn` can match on constants of a type that is `PartialEq` but not `const PartialEq`. This is accepted for backwards compatibility reasons. The file is a successful type-check/build coverage case for const trait semantics, centered on `pattern-custom-partial-eq` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `struct Y`, `const GREEN`, `fn is_green`, `struct CustomEq`, `impl Eq`, `impl PartialEq`, `fn eq`, `enum Foo`, `const BAR_BAZ`, `const EMPTY`, `fn test`, `fn main`.
- unstable features: `const_trait_impl`.
- notable attributes: `#[derive(Eq, PartialEq)]`, `#[derive(PartialEq, Eq)]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- feature gates: `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `Ensure that a `const fn` can match on constants of a type that is `PartialEq``; `but not `const PartialEq`. This is accepted for backwards compatibility reasons.`; `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 54 line(s); this report was generated from the listed source file only.
