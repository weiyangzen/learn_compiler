# Research: sources/rust/compiler/rustc_type_ir/src/canonical.rs

## Purpose

`canonical.rs` defines canonical query inputs, canonicalized values, canonical variable kinds, canonical variable values, and cache entries for canonical parameter environments. Canonicalization rewrites free inference variables into numbered canonical variables for stable trait-solver queries.

## Important APIs and Data Structures

- `CanonicalQueryInput<I, V>` combines a `Canonical<I, V>` with a `TypingModeEqWrapper`.
- `Canonical<I, V>` stores the canonicalized value, maximum universe, and canonical variable kinds.
- `CanonicalVarKind` classifies type, int, float, region, const, and placeholder canonical variables.
- `CanonicalVarValues` stores the generic-arg values used to instantiate a canonical value.
- `CanonicalParamEnvCacheEntry` caches canonical param env information and lookup tables.

## Control Flow

`Canonical::unchecked_map` maps only the value while preserving the variable metadata, relying on the caller to keep canonical variable order unchanged. `CanonicalVarKind` exposes universe extraction, universe rewriting, existential/region classification, and placeholder index extraction. `CanonicalVarValues` can detect identity mappings, identity modulo regions, create identity values from var kinds, create dummy values, and instantiate variable values using a callback. Instantiation uses an `ArrayVec` fast path for up to four variables and a cold `Vec` path for larger sets.

## Dependencies

The module depends on `Interner`, canonical bound variables, placeholders from `binder.rs`, `UniverseIndex`, `TypingModeEqWrapper`, `ArrayVec`, `HashMap`, and derive macros for visiting/folding/lifting and optional serialization/stable hashing.

## Integration Points

These types are central to trait solving and query caching. They let solver inputs and responses be represented independently of a particular inference context, then instantiated back with fresh or original variables.

## Risks

`unchecked_map` can corrupt canonical metadata if the transformed value changes variable occurrence order or set. Int and float canonical vars are restricted to the root universe. Identity-modulo-regions logic intentionally tolerates non-identity regions but not type/const deviations. Cache entries must keep variables, lookup table, and var kinds synchronized.

## Test and Build Signals

Signals include trait solver canonicalization tests, stable query cache behavior, identity response tests, universe handling for placeholders, and performance-sensitive solver paths avoiding regressions from canonical var instantiation.
