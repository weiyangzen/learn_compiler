# Research: sources/rust/compiler/rustc_type_ir/src/predicate.rs

## Purpose

`predicate.rs` defines the core data structures for trait, projection, alias, outlives, subtype, coercion, constness, and existential predicates. It supplies constructors and conversion helpers that keep generic arguments compatible with interner metadata.

## Important APIs/Data Structures

- Region predicates: `OutlivesPredicate`, `RegionEqPredicate`, and `RegionConstraint`.
- Trait predicates: `TraitRef`, `TraitPredicate`, `ImplPolarity`, and `PredicatePolarity`.
- Existential object predicates: `ExistentialPredicate`, `ExistentialTraitRef`, and `ExistentialProjection`.
- Alias data: `AliasTermKind` and `AliasTerm`.
- Projection/normalization data: `ProjectionPredicate` and `NormalizesTo`.
- Other predicates: `HostEffectPredicate`, `SubtypePredicate`, `CoercePredicate`, and `BoundConstness`.

## Control Flow

Constructors such as `TraitRef::new_from_args`, `ExistentialTraitRef::new_from_args`, `ExistentialProjection::new_from_args`, and `AliasTerm::new_from_args` call interner debug assertions to validate argument compatibility. Binder extension methods map bound values to self types, def IDs, host effect clauses, or terms. Existential predicates can be converted back into ordinary clauses by supplying a concrete self type.

Alias helpers convert between type aliases and term aliases, build unevaluated consts or alias types, extract projection trait refs and own args, rebase inherent projection args onto impl args, and replace self types. Polarity and constness enums provide small semantic operations such as `flip`, `as_str`, and `satisfies`.

## Dependencies

The file depends on interner inherent traits, `Lift`, upcasting traits, type visit extensions, `AliasTyKind`, derive macros for fold/visit/lift, and standard formatting/hash traits.

## Integration Points

`predicate_kind.rs` wraps many of these structures into clause and predicate enums. `inherent.rs` defines upcast and extraction traits around them. The solver uses `NormalizesTo` and `AliasRelate`; object safety and dyn construction use existential forms; region constraints use the region predicate forms.

## Risks

Argument compatibility is essential. Bypassing constructors or misusing `new_from_args` can create malformed trait refs or aliases. Several helpers assume the alias is a projection or inherent projection and will panic otherwise. Existential erasure and self-type restoration must avoid capturing escaping bound variables.

## Test/Build Signals

Signals include trait ref construction, dyn trait object predicates, associated type and const projections, alias normalization, inherent associated terms, negative impls, const trait bounds, subtype/coerce obligations, and region equality decomposition tests.
