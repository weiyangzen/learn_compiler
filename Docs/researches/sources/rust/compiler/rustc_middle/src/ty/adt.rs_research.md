# Research: sources/rust/compiler/rustc_middle/src/ty/adt.rs

## Purpose

`ty/adt.rs` defines rustc's interned representation of user-defined algebraic data types: structs, enums, and unions. It stores identity, variants, representation options, lang-item flags, and helpers for discriminants, fields, destructors, and sizedness.

## Important APIs/Data Structures

`AdtFlags` records kind and special properties such as constructor presence, `PhantomData`, `Box`, `ManuallyDrop`, `UnsafeCell`, `Pin`, pin projection, field-representing type, and `MaybeDangling`. `AdtDefData` stores `DefId`, variants, flags, and `ReprOptions`; `AdtDef<'tcx>` is the interned pass-by-value handle. `AdtKind` classifies struct/union/enum. Important methods include `did`, `variants`, `variant`, kind predicates, lang-item predicates, `non_enum_variant`, `all_fields`, `is_payloadfree`, variant lookup by IDs, `eval_explicit_discr`, `discriminants`, `discriminant_for_variant`, `destructor`, `async_destructor`, `sizedness_constraint`, and `field_representing_type_info`.

## Control Flow

`AdtDefData::new` builds flags from the ADT kind, attributes, constructors, and lang items. Equality and hashing mostly use the `DefId`, with debug checks that same-def data remains identical. Stable hashing caches the deep fingerprint per address and stable-hash controls. Discriminant iteration starts from the representation initial value, evaluates explicit discriminants through const evaluation, and wraps/increments for implicit values. Fast single-variant discriminant lookup walks backward to the nearest explicit discriminant and applies an offset.

## Dependencies

The file depends on ABI representation and variant indices, HIR definitions and lang items, stable hashing, type context, variants/fields/destructors from the broader `ty` module, const evaluation errors, integer layout utilities, and `rustc_type_ir` ADT traits.

## Integration Points

`AdtDef` is embedded in `TyKind::Adt`, THIR ADT expressions and patterns, layout computation, match checking, trait solving, coherence, drop checking, const evaluation, and metadata encoding. The `rustc_type_ir::inherent::AdtDef` implementation exposes rustc_middle ADTs to generic type-ir algorithms.

## Risks

Flags must stay synchronized with attributes and lang items or downstream layout/coherence/drop logic can become wrong. Discriminant evaluation mixes const eval, repr truncation, and delayed bugs for generic values. `field_representing_type_info` assumes well-formed constant generic arguments and panics on impossible shapes. Equality by `DefId` relies on interning uniqueness.

## Test/Build Signals

Build signals include stable hashing, encoding/decoding, layout, and type-ir trait compatibility. Test signals should cover enum discriminants with explicit and implicit values, repr variants, payload-free enum casts, non-exhaustive enums, lang-item ADT flags, destructors and async destructors, unsized struct tails, field-representing type queries, variant lookup by constructor and variant IDs, and metadata round trips.
