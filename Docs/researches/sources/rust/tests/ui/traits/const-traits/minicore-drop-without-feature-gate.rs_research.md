# Research: sources/rust/tests/ui/traits/const-traits/minicore-drop-without-feature-gate.rs

## Purpose
This source is a successful type-check/build coverage case for const trait semantics, centered on `minicore-drop-without-feature-gate` and const trait bounds, const impls, const closures, and effect predicates. It enables `no_core, const_trait_impl`.

## Important APIs/Data Structures
- declared items include `struct ConstDrop`, `impl const`, `fn drop`, `fn test`.
- unstable features: `no_core`, `const_trait_impl`.
- imports/crates: `extern crate minicore;`, `use minicore::*;`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- harness directives: `aux-build:minicore.rs`; `compile-flags: --crate-type=lib -Znext-solver`; `revisions: yes no`.
- source imports/crates: `extern crate minicore;`; `use minicore::*;`.
- feature gates: `no_core`, `const_trait_impl`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `aux-build:minicore.rs`; `compile-flags: --crate-type=lib -Znext-solver`; `revisions: yes no`; `[yes] check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 26 line(s); this report was generated from the listed source file only.
