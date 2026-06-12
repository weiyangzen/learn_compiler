# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/region.rs

## Purpose
This file defines the next-solver representation of regions/lifetimes for rust-analyzer's database interner, including early/late parameter regions, placeholders, variables, erased regions, and region assumption slices.

## Important APIs/Data Structures
- `Region<'db>` is an interned wrapper around `RegionKind<'db>`.
- Constructors include `new_early_param`, `new_placeholder`, `new_var`, `new_erased`, `new_bound`, `new_static`, and `error`.
- `EarlyParamRegion` records a lifetime parameter id plus index.
- `LateParamRegion` models late-bound function parameters with a scope and `BoundRegionKind`.
- `RegionAssumptions` interns generic-argument outlives predicates.

## Control Flow
Region construction interns a transmuted `RegionKind`. `type_flags` maps each region kind to rustc `TypeFlags`. Fold, visit, relate, and inherent region trait implementations delegate to rustc type-ir hooks. `outer_exclusive_binder` reports shifted binders for bound regions and `INNERMOST` otherwise.

## Dependencies
The module depends on `hir_def::LifetimeParamId`, interning macros, rustc region/binder/flag/relation traits, `GenericArg`, `OutlivesPredicate`, `SolverDefId`, and `DbInterner`.

## Integration Points
Regions are embedded in types, predicates, external constraints, and placeholder replacement during normalization. The inherent `Region` implementation makes these wrappers usable by rustc-next-solver generic algorithms.

## Risks
Unsafe lifetime transmutation underpins all interned region storage. Flag computation must stay aligned with rustc semantics; stale flags can break fast paths and visitors. `LateParamRegion` comments note it usually needs a named bound region because the scope is used to distinguish parameters.

## Test/Build Signals
No local tests are present. Lifetime behavior is validated indirectly by inference, closure capture, coercion, and solver tests that display erased, placeholder, or bound lifetimes.
