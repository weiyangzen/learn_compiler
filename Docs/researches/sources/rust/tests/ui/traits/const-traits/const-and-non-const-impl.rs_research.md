# Research: sources/rust/tests/ui/traits/const-traits/const-and-non-const-impl.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `const-and-non-const-impl` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, const_ops`.

## Important APIs/Data Structures
- declared items include `struct Int`, `impl const`, `type Output`, `fn add`, `impl std`, `type Output`, `fn add`, `impl const`, `type Output`, `fn add`, `fn main`.
- unstable features: `const_trait_impl`, `const_ops`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- feature gates: `const_trait_impl`, `const_ops`.

## Integration Points
- This report should be read as a leaf UI test tied to const trait bounds, const impls, const closures, and effect predicates. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with HIR lowering, trait predicate collection, obligation solving, and diagnostic recovery for rejected trait syntax or unsatisfied bounds.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.
- trait solver behavior changes can alter obligation assembly, normalization, or error recovery.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: only traits defined in the current crate can be implemented for primitive types`; `ERROR: conflicting implementations of trait`.
- Source size: 31 line(s); this report was generated from the listed source file only.
