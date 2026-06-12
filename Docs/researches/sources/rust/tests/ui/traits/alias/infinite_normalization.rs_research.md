# Research: sources/rust/tests/ui/traits/alias/infinite_normalization.rs

## Purpose
This test used to get stuck in an infinite recursion during normalization.  issue: https://github.com/rust-lang/rust/issues/133901 The file is a negative diagnostic coverage case for trait aliases, centered on `infinite-normalization` and trait-alias parsing, expansion, object use, and obligation assembly. It enables `trait_alias`.

## Important APIs/Data Structures
- declared items include `fn foo`, `trait Baz`, `fn main`.
- unstable features: `trait_alias`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `ignore-parallel-frontend query cycle`.
- feature gates: `trait_alias`.

## Integration Points
- This report should be read as a leaf UI test tied to trait-alias parsing, expansion, object use, and obligation assembly. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: `This test used to get stuck in an infinite`; `recursion during normalization.`; `issue: https://github.com/rust-lang/rust/issues/133901`; `ignore-parallel-frontend query cycle`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: : cycle detected when computing the implied predicates of `Baz``.
- Source size: 11 line(s); this report was generated from the listed source file only.
