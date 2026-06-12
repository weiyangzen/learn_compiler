# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/binder.rs

## Purpose

This file provides stored forms for early binders, polymorphic function signatures, and trait references. It bridges owned/stored solver data with lifetime-parameterized `EarlyBinder`, `Binder`, `PolyFnSig`, and `TraitRef` values.

## Important APIs/Data Structures

- `StoredEarlyBinder<T>` wraps stored data and can rebind it as `EarlyBinder`.
- Specialized `get` methods exist for stored types, generic args, clauses, poly fn signatures, and trait refs.
- `StoredPolyFnSig` stores bound vars, input/output types, and function signature kind.
- `StoredTraitRef` stores a `TraitId` and stored generic arguments.
- `StoredTraitRef` derives type folding/visiting while ignoring the raw trait definition id.

## Control Flow

Callers store a value with `StoredEarlyBinder::bind` or by constructing specialized stored wrappers. `get_with` converts the inner stored data to a borrowed solver value and wraps it with `EarlyBinder::bind`. `StoredPolyFnSig::new` decomposes a `PolyFnSig` into stored bound vars, stored input/output types, and a static function signature kind; `get` reconstructs the binder. `StoredTraitRef::new` records the trait id and arguments; `get` rebuilds a `TraitRef` with the provided interner.

## Dependencies

- Uses next-solver types for binders, function signatures, clauses, generic args, trait refs, and stored interned forms.
- Uses `hir_def::TraitId` for stable trait identity.
- Uses local derive macros for folding and visiting.

## Integration Points

- Query outputs and cached data use stored wrappers to avoid exposing borrowed solver lifetimes directly.
- Function signatures and trait refs can be reconstructed under a current database lifetime when needed.
- Trait solving, obligation construction, and type display can move between stored and live forms through these APIs.

## Risks

- Stored forms must preserve binder variables exactly; missing or reordered bound vars corrupt higher-ranked signatures.
- `FnSigKind<'static>` is stored by reconstructing ABI/safety/variadic fields; future fields would need updates.
- `StoredTraitRef` ignores `def_id` for type visiting, which is correct for non-type identity but important to remember for traversal semantics.
- `skip_binder` is available and can be misused if callers ignore binder structure.

## Test/Build Signals

- Higher-ranked function signature, trait reference, and obligation tests exercise reconstruction.
- Build failures after changes to `FnSig`, `TraitRef`, or stored interned types indicate this adapter needs updates.
- Incorrect binder storage often appears as solver mismatches or escaping-bound-variable errors.
