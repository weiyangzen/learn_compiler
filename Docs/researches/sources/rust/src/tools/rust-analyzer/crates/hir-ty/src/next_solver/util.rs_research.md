# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/util.rs

## Purpose
This file provides miscellaneous next-solver utilities for primitive type conversion, enum discriminants, universe scanning, bottom-up folding, sizedness analysis, explicit item bounds, placeholder restoration, trait upcasting, and clause-to-obligation conversion.

## Important APIs/Data Structures
- `Discr`, `IntegerTypeExt`, `IntegerExt`, `FloatExt`, and `PrimitiveExt` handle ABI primitive conversions and discriminant math.
- `MaxUniverse` visits a value to find the greatest placeholder universe.
- `BottomUpFolder` applies caller-provided operations after recursively folding children.
- `sizedness_constraint_for_ty` and `sizedness_fast_path` implement sizedness helpers.
- `PlaceholderReplacer` reverses placeholder substitution back to bound variables.
- `upcast_choices` and `clauses_as_obligations` support trait-object/upcast and fulfillment plumbing.

## Control Flow
Primitive helpers map rustc ABI types to cached default `Ty` values. Sizedness helpers recursively inspect type structure, using representability and ADT tail types for struct-like values. `PlaceholderReplacer` resolves inference/region variables opportunistically, then converts matching placeholders to bound vars based on universe-index bookkeeping and current de Bruijn depth.

## Dependencies
It depends on rustc ABI layout types, rustc type-ir fold/visit/elaboration APIs, next-solver inference and folding utilities, `ParamEnv`, `Predicate`, `Clause`, `Ty`, `Const`, `Region`, and `representability::Representability`.

## Integration Points
Solver fast paths, normalization, specialization, dyn upcasting, enum layout/discriminants, and explicit bounds on associated/opaque items all use this file. It fills gaps between rustc generic algorithms and rust-analyzer database-specific data.

## Risks
`HasDataLayout for DbInterner` is `unimplemented!()`, yet primitive layout helpers call data-layout methods for pointer-sized integers. Several functions panic on unexpected type forms. `sizedness_fast_path` intentionally returns `true` for `MetaSized` as a temporary feature workaround, so semantic changes here are high risk.

## Test/Build Signals
Coverage is indirect through coercion, dyn upcast, enum discriminant, closure normalization, and sizedness tests. The coercion tests explicitly exercise trait-object upcasting and unsizing paths.
