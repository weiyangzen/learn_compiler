# Research: sources/rust/tests/ui/traits/const-traits/ice-126148-failed-to-normalize.rs

## Purpose
This source is a negative diagnostic coverage case for const trait semantics, centered on `ice-126148-failed-to-normalize` and const trait bounds, const impls, const closures, and effect predicates. It enables `const_trait_impl, try_trait_v2, try_trait_v2_residual, const_try, const_try_residual`.

## Important APIs/Data Structures
- declared items include `struct TryMe`, `struct Error`, `impl const`, `impl const`, `type Output`, `type Residual`, `impl const`, `type TryType`, `fn t`, `const _`, `fn main`.
- unstable features: `const_trait_impl`, `try_trait_v2`, `try_trait_v2_residual`, `const_try`, `const_try_residual`.
- imports/crates: `use std::ops::{FromResidual, Residual, Try};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases expected-error annotations pin 2 compiler error site(s).

## Dependencies
- source imports/crates: `use std::ops::{FromResidual, Residual, Try};`.
- feature gates: `const_trait_impl`, `try_trait_v2`, `try_trait_v2_residual`, `const_try`, `const_try_residual`.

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
- diagnostic examples: `ERROR: not all trait items implemented`; `ERROR: not all trait items implemented`.
- Source size: 30 line(s); this report was generated from the listed source file only.
