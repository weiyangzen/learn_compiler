# Research: sources/rust/compiler/rustc_borrowck/src/type_check/constraint_conversion.rs

## Purpose

`constraint_conversion.rs` converts region constraints returned by canonical/type operations into borrowck's MIR-local region constraint structures. It translates lifetime outlives predicates into `OutlivesConstraint`s, type outlives predicates into either further constraints or `TypeTest`s, handles placeholders, and instantiates propagated closure requirements into parent bodies.

## Important APIs and Data Structures

- `ConstraintConversion<'a, 'tcx>` holds inference context, universal regions, region-bound pairs, known type-outlives obligations, locations, span, category, closure-origin flag, and the mutable `MirTypeckRegionConstraints`.
- `convert_all()` processes `QueryRegionConstraints`.
- `apply_closure_requirements()` maps closure requirement region vids through closure args and emits corresponding predicates.
- `convert()` recursively processes `ArgOutlivesPredicate`s until all derived predicates are consumed.
- `add_outlives()` appends `OutlivesConstraint`.
- `add_type_test()` appends `TypeTest`.
- The `TypeOutlivesDelegate` implementation receives decomposed type-outlives results from `TypeOutlives`.

## Control Flow

`convert_all` elaborates higher-ranked assumptions, then iterates query constraints and calls `convert` for every outlives predicate. `convert` maintains a worklist. Lifetime-vs-lifetime predicates become direct region-vid constraints. Type-vs-lifetime predicates resolve inference variables, optionally deeply normalize under the next trait solver, and invoke `TypeOutlives::type_must_outlive`, which calls back into the delegate.

Delegate callbacks either push subregion constraints or create `TypeTest`s for verify bounds. Placeholders are replaced with NLL region variables before type tests are stored, because later verification must not create fresh region variables.

Closure requirements are applied by building a closure region mapping, substituting each propagated subject/outlived region through that mapping, temporarily restoring the original blame category and span, and converting the instantiated predicate with `from_closure` set.

## Dependencies

This file depends on `QueryRegionConstraints`, `RegionBoundPairs`, `TypeOutlives`, `VerifyBound`, `GenericKind`, `DeeplyNormalize`, `UniversalRegions`, `MirTypeckRegionConstraints`, `OutlivesConstraint`, `TypeTest`, `ClosureRegionRequirements`, `ClosureOutlivesSubject`, and MIR `Locations`/`ConstraintCategory`.

## Integration Points

`canonical.rs` invokes `ConstraintConversion` after every type operation. `free_region_relations.rs` uses it to convert constraints from signature normalization and implied bounds. `root_cx.rs` uses it to apply nested closure requirements. Region inference later consumes the produced outlives constraints and type tests.

## Risks

The `add_outlives` direction is easy to confuse: the delegate call for `a: b` stores `sup = b` and `sub = a` according to rustc's region predicate representation in this path. Category overriding preserves more specific caller categories; changing it can degrade diagnostics. Placeholder conversion must occur before tests are stored. Recursive type-outlives processing is recursion-limit guarded but still sensitive to normalization cycles and next-solver behavior.

## Test and Build Signals

Signals include correct conversion of trait solver region constraints, type-outlives obligations, higher-ranked assumptions, closure propagated requirements, placeholder verify bounds, and next-solver normalization-created constraints. Failures surface as missing region errors, spurious type-test failures, or wrong blame spans/categories.
