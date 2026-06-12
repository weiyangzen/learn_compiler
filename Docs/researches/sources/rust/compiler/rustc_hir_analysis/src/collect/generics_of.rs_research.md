# Research: sources/rust/compiler/rustc_hir_analysis/src/collect/generics_of.rs

## Purpose

This file implements the `generics_of` query for local definitions. It computes a `ty::Generics` value from HIR nodes, including parent generics, implicit `Self`, early-bound lifetimes, type and const parameters, defaults, closure/coroutine dummy parameters, const block dummy parameters, and captured opaque lifetimes.

It also handles special generic ownership rules for RPITITs, opaque types, anon consts, closures, const blocks, variants, constructors, and fields.

## Important APIs and Data Structures

- `generics_of(tcx, def_id) -> ty::Generics` is the main query provider.
- `ParamDefaultPolicy` classifies whether generic parameter defaults are allowed, linted for future compatibility, or rejected.
- `param_default_policy(node)` maps HIR node kinds to that policy.
- `has_late_bound_regions(tcx, node)` detects whether a function-like item has late-bound regions and returns a representative span.
- `LateBoundRegionsDetector` is a visitor nested in `has_late_bound_regions` that tracks binder depth through function pointer types, unsafe binders, and poly trait refs.
- `AnonConstInParamTyDetector` detects anon consts that appear inside const parameter types, which affects whether generic const expression anon consts inherit generics.

## Control Flow

`generics_of` first checks for RPITIT trait-side metadata. For these synthetic associated types, it combines the parent trait generics, the parent function generics, and the opaque generics into one compressed generic list. It rewrites parameter indexes to account for the merged parent count and returns early.

For ordinary definitions, it maps the `LocalDefId` to a HIR node and computes a parent definition. Impl items, trait items, variants, ctors, and fields inherit from their parent item. Opaque types inherit from the function, associated function, type alias, or associated type that owns their origin. Closures and const blocks inherit from the local typeck root. Free items, foreign items, and generic params have no generics parent.

Anon const parent selection is the most specialized branch. Non-generic min const args get no generics. Generic const args, repeat expression counts, and most generic const expressions inherit parent generics. Defaults for const parameters truncate the inherited generics to parameters left of the defaulted parameter, while setting the parent to the parent's parent to avoid duplicated args. Generic const expressions inside const parameter types and most non-type-system anon consts do not inherit generics, except field defaults and type patterns.

After parent selection, traits and trait aliases synthesize the implicit `Self` type parameter at index 0. The query then appends early-bound lifetimes, type parameters, and const parameters from HIR generics, applying default policies and emitting lints or errors when defaults are invalid.

Closure and coroutine closure nodes append dummy type parameters used by closure/coroutine args. Const blocks append a dummy type placeholder. Opaque types append captured lifetime parameters from `tcx.opaque_captured_lifetimes`.

Finally the function builds `param_def_id_to_index`, sets `has_self`, and records whether late-bound regions were found.

## Dependencies

- HIR node classification through `rustc_hir::Node`, item/trait/impl/opaque/closure/generic parameter kinds, and visitors.
- `rustc_middle::ty::Generics`, `GenericParamDef`, `GenericParamDefKind`, `ImplTraitInTraitData`, de Bruijn indexes, and bound variable metadata.
- Lifetime resolution data from `crate::middle::resolve_bound_vars` via `tcx.named_bound_var`, `tcx.is_late_bound`, and related queries.
- Lint and diagnostics support from `rustc_session::lint`, `rustc_errors`, and `span_bug`.
- Helper `super::early_bound_lifetimes_from_generics` from `collect.rs`.

## Integration Points

- Registered as the `generics_of` provider by `collect.rs`.
- Its output is consumed by type lowering, predicate collection, item bounds, type/const defaults, instantiation, opaque lowering, closure args, and param-env construction.
- `item_bounds.rs` and `predicates_of.rs` rely on generic parameter indexes and ownership when remapping associated type bounds, RPITIT predicates, and anon const predicates.
- The anon const default truncation behavior is paired with compensating logic in `explicit_predicates_of` for const parameter defaults.

## Risks

- Generic parameter index arithmetic is fragile, especially for RPITITs and opaque captured lifetimes. Off-by-one errors can corrupt identity args or cause ICEs during instantiation.
- The anon const default path intentionally changes the parent relationship and truncates parameters. Predicate collection must stay in sync with this or param-envs will miss required assumptions.
- Late-bound region detection must respect nested binders; incorrectly treating late-bound regions as early-bound, or the reverse, affects ABI/signature identity and higher-ranked bounds.
- Default policy changes can alter diagnostics and compatibility lints for functions, impls, associated items, and foreign items.
- Closure and const block dummy parameters are "junk" definitions whose length and order still matter to downstream args structures.

## Test/Build Signals

- Tests for RPITITs, async functions in traits, return-position impl trait, and opaque lifetime capture signal the synthetic/opaque branches.
- Generic const expression tests involving const parameter defaults, forward-declared parameters, repeat counts, and const args signal anon const parent behavior.
- UI tests for invalid generic parameter defaults on functions, impls, associated items, foreign items, and const items signal `ParamDefaultPolicy`.
- Higher-ranked lifetime tests on function signatures, function pointers, unsafe binders, and poly trait refs signal `has_late_bound_regions`.
- ICEs involving generic arg indexes, identity substitutions, closure args, or const block args are high-value build signals for this query.
