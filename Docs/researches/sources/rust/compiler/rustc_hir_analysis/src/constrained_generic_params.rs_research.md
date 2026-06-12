# Research: sources/rust/compiler/rustc_hir_analysis/src/constrained_generic_params.rs

## Purpose
`constrained_generic_params.rs` identifies which impl generic parameters are constrained by the impl self type, trait reference, and projection predicates. This supports RFC 447-style rules that reject impl generics whose values cannot be uniquely determined.

## Important APIs/Data Structures
- `Parameter(pub u32)` is a normalized key for type, lifetime, and const generic parameter indices.
- `parameters_for_impl()` returns the set of parameters constrained by either an impl trait ref or, for inherent impls, the self type.
- `parameters_for()` walks an arbitrary type-foldable value and returns parameter indices it constrains, optionally including non-injective uses.
- `ParameterCollector` implements `TypeVisitor` to collect `ty::Param`, `ReEarlyParam`, and `ConstKind::Param`.
- `identify_constrained_generic_params()` prepares predicates and forwards to `setup_constraining_predicates()`.
- `setup_constraining_predicates()` topologically reorders projection predicates so projections that determine new parameters are processed before predicates that need those parameters.

## Control Flow
Initial impl header processing calls `parameters_for_impl()` to seed constrained parameters from the trait ref or self type. `parameters_for()` expands free alias types unless nonconstraining parameters are requested, then visits the value with `ParameterCollector`. When `include_nonconstraining` is false, projections, inherent aliases, opaques, and unevaluated const expressions are treated as non-injective and are not traversed for constrained output parameters.

Predicate setup performs an in-place fixed-point iteration. It scans the predicate list from the current sorted prefix, looking for projection clauses whose projection input parameters are already constrained. It skips projections for associated types of the impl trait itself, extends the constrained set with parameters from the projection term's output, and swaps each ready predicate into the sorted prefix. Iteration stops when no additional projection can be moved.

## Dependencies
- Uses `rustc_middle::ty` foldable/visitable infrastructure, `TyCtxt`, clauses, projections, aliases, regions, and const kinds.
- Uses `tcx.expand_free_alias_tys()` to avoid treating free aliases as opaque when collecting constraining parameters.
- Consumes `ty::GenericPredicates`, `ty::TraitRef`, and predicate spans from collection code.
- Uses `tracing::debug` for detailed predicate ordering diagnostics.

## Integration Points
- Impl well-formedness and coherence checks use these constrained parameter sets to diagnose unconstrained impl generics.
- `errors.rs` contains `UnconstrainedGenericParameter`, whose data is driven by this analysis elsewhere in the crate.
- Predicate order produced here affects consumers that process impl predicates in a single pass.
- Alias and projection handling must align with type lowering and trait solving expectations for injectivity.

## Risks
- The fixed-point sort is intentionally pragmatic and may be quadratic or worse when repeated `parameters_for()` traversals are expensive.
- Treating projections, opaques, and unevaluated consts as non-injective is central to soundness; relaxing it can incorrectly accept unconstrained parameters.
- Skipping projections from the impl trait ref prevents self-referential associated type constraints from falsely constraining parameters.
- Free alias expansion is required before collection; unexpected free aliases are treated as a compiler bug.
- Const expressions are only considered constraining when they are direct const parameters, not arbitrary unevaluated expressions.

## Test/Build Signals
- UI tests for E0207-style unconstrained type, const, and lifetime parameters should cover self type, trait ref, and where-clause projection cases.
- Projection ordering tests should include dependent projections where one associated type output determines another predicate's input.
- Alias-related tests should cover free type aliases in impl headers and projections inside aliases.
- Const generic tests should verify direct const params are accepted and non-injective const expressions are rejected or diagnosed.
