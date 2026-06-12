# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/traits.rs

## Purpose
Parses trait-system marker attributes controlling dispatch, dyn compatibility, specialization, coherence, and fundamental type/trait behavior.

## Important APIs/data structures
`RustcSkipDuringMethodDispatchParser` is the only structured parser, producing `RustcSkipDuringMethodDispatch { array, boxed_slice }`. Marker parsers include `RustcParenSugarParser`, `MarkerParser`, `RustcDenyExplicitImplParser`, `RustcDynIncompatibleTraitParser`, `RustcSpecializationTraitParser`, `RustcUnsafeSpecializationMarkerParser`, `RustcCoinductiveParser`, `RustcAllowIncoherentImplParser`, and `FundamentalParser`.

## Control flow
Skip-during-dispatch requires a non-empty list of identifiers `array` and/or `boxed_slice`, rejects literals/unknown items, validates no args, and reports duplicates by toggling booleans. Marker parsers use the no-args adapter.

## Dependencies
Uses `std::mem::replace` for duplicate detection, shared parser traits/context, `ArgParser`, target policies, and HIR `AttributeKind` variants.

## Integration points
Trait selection, method dispatch, coherence, specialization, and object-safety/dyn compatibility code consume these markers.

## Risks
Most attributes are internal and semantically powerful. Incorrect target allowances could change trait solver behavior or allow markers on unsupported items.

## Test/build signals
Cover skip-dispatch valid/duplicate/empty/unknown arguments, no-args marker validation, trait-only placement, method placement for incoherent impl allowance, and downstream trait behavior.
