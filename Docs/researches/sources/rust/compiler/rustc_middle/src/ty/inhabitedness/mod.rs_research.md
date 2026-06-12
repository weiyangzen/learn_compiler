# Research: sources/rust/compiler/rustc_middle/src/ty/inhabitedness/mod.rs

## Purpose

`inhabitedness/mod.rs` wires inhabitedness predicates into rustc's type system. It computes whether ADTs, variants, tuples, arrays, `!`, generic aliases, and local opaque types may have values, while preserving visibility restrictions for private uninhabited fields.

## Important APIs and Data Structures

- `provide` installs `inhabited_predicate_adt` and `inhabited_predicate_type` query providers.
- `inhabited_predicate_adt` computes an ADT predicate as the disjunction of its variants.
- `VariantDef::inhabited_predicate` computes a variant predicate from its field types and field visibility.
- `Ty::inhabited_predicate` is the main public type method.
- `Ty::is_inhabited_from` and `Ty::is_privately_uninhabited` are convenience predicates for module-aware and module-agnostic checks.
- `inhabited_predicate_type` handles query-backed ADT, tuple, and array cases.

## Control Flow

`Ty::inhabited_predicate` first handles cheap or special cases: unions and applicable non-exhaustive ADTs are considered inhabited, `Never` is uninhabited, params and certain aliases become `GenericType`, foreign opaque types are inhabited, local opaque types become `OpaqueType`, and the empty tuple is inhabited. ADTs, non-empty tuples, and arrays then go through `tcx.inhabited_predicate_type`.

For ADTs, `inhabited_predicate_adt` checks local representability before collecting variant predicates and combining them with `InhabitedPredicate::any`. A variant combines all field predicates with `all`; enum fields use their predicate directly, while struct fields with restricted visibility add `NotInModule(from)` as an alternative so the uninhabitedness only applies where the private field is visible. Arrays collapse known zero length to `True`, known nonzero length to the element predicate, and unknown length to `element_predicate OR ConstIsZero(len)`.

## Dependencies

This module depends on `InhabitedPredicate`, query `Providers`, `TyCtxt`, `TyKind`, `VariantDef`, `Visibility`, `DefId`, ADT definitions, field `type_of`, `instantiate_identity`, `skip_norm_wip`, array const evaluation, and `TypeVisitableExt` checks for inference.

## Integration Points

The module is registered from `ty::provide` and supplies query-backed inhabitedness for the wider compiler. It integrates with pattern matching through `is_inhabited_from`, with private-field visibility through `Visibility::Restricted`, with opaque type reveal paths through `OpaqueTypeKey`, and with representability checking by ensuring local ADTs are checked before their predicate is used.

## Risks

Visibility handling is subtle: treating restricted fields as globally uninhabited would reject valid code outside private modules, while treating them as always hidden would miss unreachable patterns. Non-exhaustive foreign ADTs must remain inhabited for forward compatibility. Generic aliases and projections must remain symbolic until a `TypingEnv` can normalize them. Arrays require the zero-length exception to avoid reporting `[!; 0]` as uninhabited.

## Test and Build Signals

Relevant tests include pattern matching on structs with private `!` fields, zero-variant enums, arrays of uninhabited types with const lengths, non-exhaustive foreign ADTs, and local opaque types. Query provider registration should compile cleanly through `ty::provide`, and debug instrumentation on `Ty::inhabited_predicate` should expose expected predicate shapes in tracing runs.
