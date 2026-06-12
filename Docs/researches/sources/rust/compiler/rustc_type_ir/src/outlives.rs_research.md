# Research: sources/rust/compiler/rustc_type_ir/src/outlives.rs

## Purpose

`outlives.rs` decomposes a type into the components that must outlive a region for `T: 'a` to hold. It implements RFC 1214-style component collection and special handling for aliases/projections, closures, coroutines, placeholders, and unresolved inference variables.

## Important APIs/Data Structures

- `Component<I>` represents required outlives contributors: `Region`, `Param`, `Placeholder`, `UnresolvedInferenceVariable`, `Alias`, or `EscapingAlias(Vec<Component<I>>)`.
- `push_outlives_components(cx, ty, out)` collects components for a fully resolved type.
- `OutlivesCollector` is the internal `TypeVisitor` with a visited-type set.
- `compute_alias_components_recursive(cx, alias_ty, out)` collects components from alias arguments, respecting alias variances.
- `declared_bounds_from_definition(cx, alias_ty)` extracts declared outlives bounds from the alias item definition.

## Control Flow

`push_outlives_components` visits the type with `OutlivesCollector`. The visitor handles special constructors before falling back to `super_visit_with`. Function definitions ignore shallow lifetime args for historical compatibility. Closures and coroutine closures visit tupled upvars; coroutines additionally visit resume type but ignore interior witness regions. Non-escaping aliases are emitted as alias components; escaping aliases recursively collect argument components and wrap them in `EscapingAlias`.

`declared_bounds_from_definition` instantiates item self-bounds with alias args, skips in-progress normalization wrappers, keeps only type-outlives clauses with no bound vars, and returns their regions.

## Dependencies

The module depends on `SsoHashSet`, `SmallVec`, interner inherent traits, type visiting traits, `AliasTy`, `OutlivesPredicate`, and `Unnormalized`.

## Integration Points

Region checking, implied bounds, and well-formedness logic consume these components to decide what outlives obligations are required. Alias handling integrates with interner-provided alias variances and item bounds.

## Risks

The visitor assumes the input type is fully resolved, but records unresolved inference vars defensively. Alias handling is deliberately conservative for escaping bound vars and could affect implied-bounds compatibility. The `FnDef` lifetime-argument hack preserves legacy behavior and is easy to break unintentionally.

## Test/Build Signals

Signals include regionck tests for RFC 1214, associated type outlives bounds, higher-ranked projections, closures/coroutines with captured values, function definition lifetime args, and implied-bound tests involving aliases with bivariant parameters.
