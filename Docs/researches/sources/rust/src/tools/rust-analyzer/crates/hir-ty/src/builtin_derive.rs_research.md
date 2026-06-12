# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/builtin_derive.rs

## Purpose

This file synthesizes type-system information for compiler-known derive implementations. It constructs generics, implemented trait references, predicates, and parameter environments for derives such as `Copy`, `Clone`, `Debug`, `Hash`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`, `Default`, `CoerceUnsized`, and `DispatchFromDyn`.

## Important APIs/Data Structures

- `generics_of(interner, id)` returns the derived impl generics, adding an extra pointee parameter for coercion derives.
- `generic_params_count(db, id)` reports the derived impl parameter count.
- `impl_trait(interner, id)` returns the derived impl's `TraitRef`.
- `predicates(db, impl_)` is a tracked query producing `GenericPredicates`.
- `param_env(interner, id)` lowers predicates into a `ParamEnv`.
- `trait_args` builds trait generic arguments for self-type-based traits.
- `simple_trait_predicates` adds trait bounds on type parameters and associated type projections found in fields.
- `coerce_pointee_params`, `replace_pointee`, and `MentionsPointee` implement special coercion-derive handling.

## Control Flow

For ordinary derives, `generics_of` mirrors the ADT generics and `impl_trait` builds a trait ref over `Self` or `(Self, Self)` for partial comparison traits. `predicates` generally starts with the ADT predicates, adds bounds requiring each type parameter to implement the derived trait, and scans field types for associated type projections that also need trait bounds. `Default` on enums is special-cased to avoid extra bounds.

For `CoerceUnsized` and `DispatchFromDyn`, the code identifies the pointee type parameter. If there is exactly one type parameter it uses that; otherwise it looks for `#[pointee]` metadata and then falls back to the first type parameter. It creates a synthetic additional type parameter, builds a changed self type by replacing the pointee parameter, duplicates predicates that mention the original pointee with the new pointee substituted, and adds an `Unsize` bound from old pointee to new pointee when available.

## Dependencies

The file depends on `hir_def` IDs, builtin derive metadata, generic parameter data, attribute flags, field types, and module/crate lookup. Type construction depends on `HirDatabase`, `GenericPredicates`, and next-solver types such as `DbInterner`, `TraitRef`, `Ty`, `GenericArgs`, `Clause`, `ParamEnv`, and fold/visit traits.

## Integration Points

These synthesized impls are discovered through definition maps and fed into the trait solver, HIR display, and tests. The logic integrates with language items for derived traits and with ADT field type queries to generate the bounds that make derived impls behave as if the compiler had written them.

## Risks

The coercion derive path uses a deliberate hack: the synthetic parameter reuses an existing trait parameter ID to avoid leaking dummy IDs to the IDE layer. That makes assumptions about trait generic layout. Associated type projection scanning is structural and can over- or under-approximate rustc derive bounds in unusual field types. If language items are missing, callers are expected not to pass the impl to the solver, and `expect` calls encode that contract.

## Test/Build Signals

This file includes tests for ordinary derive trait refs, coercion derive trait refs, ordinary derive predicates, and coercion derive predicates using fixture crates and `expect-test`. Useful commands are `cargo test -p hir-ty builtin_derive`. Broader trait-solver tests also signal regressions in synthesized bounds.
