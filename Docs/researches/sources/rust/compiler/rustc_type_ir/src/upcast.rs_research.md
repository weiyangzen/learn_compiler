# Research: sources/rust/compiler/rustc_type_ir/src/upcast.rs

## Purpose

`upcast.rs` defines small interner-aware conversion traits analogous to `Into` and `From`. The traits let type-ir code convert between related representations while passing the current interner/context to conversions that need allocation or canonical construction.

## Important APIs and Data Structures

- `Upcast<I, T>` provides `upcast(self, interner) -> T`.
- `UpcastFrom<I, T>` provides the conversion implementation point `upcast_from(from, interner) -> Self`.
- A blanket `Upcast` impl delegates to `U: UpcastFrom<I, T>`.
- An identity `UpcastFrom<I, T> for T` returns the input unchanged.

## Control Flow

A caller invokes `value.upcast(interner)`. Type inference selects the target `U`, then the blanket impl dispatches to `U::upcast_from(value, interner)`. If source and destination types are identical, the identity impl ignores the interner and returns the original value.

## Dependencies

This file is standalone except for generic type parameters. Its semantic dependency is the broader `Interner` pattern used by `rustc_type_ir`, even though the traits do not constrain `I` directly.

## Integration Points

`Unnormalized<Binder<TraitRef>>::to_host_effect_clause` uses `upcast` to turn a `ClauseKind` into an interner-specific clause. Other type-ir modules can add `UpcastFrom` impls for conversions that need arena allocation, canonicalization, or interner-specific wrapping while preserving a uniform call style.

## Risks

The blanket identity conversion can mask accidental no-op conversions if the expected target type is inferred incorrectly. Because `I` is unconstrained here, implementors must enforce any required interner invariants in their own `UpcastFrom` impls. Ambiguous type inference at call sites may require explicit target types.

## Test and Build Signals

Compilation of downstream generic conversions is the main signal. Relevant tests are trait/type-ir code paths that upcast clause kinds or predicates into interner-owned forms, plus inference diagnostics for ambiguous conversion targets.
