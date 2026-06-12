# Research: sources/rust/tests/ui/traits/const-traits/mutually-exclusive-trait-bound-modifiers.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `mutually-exclusive-trait-bound-modifiers` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl`.

## Important APIs/Data Structures
- declared items include `fn maybe_const_maybe`, `fn const_maybe`, `fn maybe_const_negative`, `fn const_negative`, `trait Trait`, `fn main`.
- unstable features: `const_trait_impl`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 9 compiler error site(s).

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
- expected diagnostics: ERROR=9.
- diagnostic examples: `ERROR: `[const]` trait not allowed with `?` trait polarity modifier`; `ERROR: `[const]` can only be applied to `const` traits`; `ERROR: `[const]` can only be applied to `const` traits`; `ERROR: `const` trait not allowed with `?` trait polarity modifier`; `ERROR: `const` can only be applied to `const` traits`.
- Source size: 22 line(s); this report was generated from the listed source file only.
