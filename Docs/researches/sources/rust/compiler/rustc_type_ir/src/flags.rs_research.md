# Research: sources/rust/compiler/rustc_type_ir/src/flags.rs

## Purpose

`flags.rs` computes and defines cached structural flags for types, predicates, clauses, constants, regions, patterns, and generic arguments. These flags let hot paths ask questions such as "does this value contain inference variables, regions, aliases, errors, or escaping bound vars?" without walking the full structure every time.

## Important APIs/Data Structures

- `TypeFlags` is a bitflag set covering params, inference vars, placeholders, local names, aliases, errors, regions, bound vars, erased regions, further-specializable values, freshened vars, binder vars, coroutines, and canonical bounds.
- `FlagComputation<I>` accumulates `flags` plus `outer_exclusive_binder`, which tracks the binder depth needed by the value.
- Entry points are `FlagComputation::for_kind`, `for_predicate`, `for_const_kind`, and `for_clauses`.
- Helpers such as `add_kind`, `add_predicate_atom`, `add_const_kind`, `add_args`, and `bound_computation` perform the structural traversal.

## Control Flow

Each public constructor initializes an empty computation and then dispatches to a specific `add_*` routine. `add_kind` matches `TyKind`, sets direct flags for leaf variants, and recurses through arguments, regions, constants, existential predicates, function signatures, and unsafe binders. `add_predicate_atom` maps each `PredicateKind` or `ClauseKind` to the fields that can carry type information. `bound_computation` computes under a binder, notes binder variables, then shifts the computed outer binder depth back out when merging.

## Dependencies

This file depends on the `Flags` abstraction from `visit`, interner-associated data traits from `inherent::*`, `TyKind`, `ConstKind`, `PredicateKind`, `ClauseKind`, `TermKind`, `ValTreeKind`, and binder/index definitions from the crate root.

## Integration Points

The computed flags back the `Flags` trait implemented by interner-specific interned values. Other modules use them to skip traversal in folders and visitors, determine cache eligibility, detect normalization opportunities, reject local inference artifacts from global caches, and handle escaping bound variables correctly.

## Risks

Any missed field or missed variant produces stale flags, which can lead to skipped traversal, incorrect cache use, or missing normalization. Binder depth accounting is subtle: `bound_computation`, `add_bound_var`, and `add_exclusive_binder` must stay aligned with binder semantics. Composite flags such as `HAS_FREE_LOCAL_NAMES`, `HAS_ALIAS`, and `HAS_BOUND_VARS` must be updated when adding new primitive bits.

## Test/Build Signals

Match exhaustiveness catches many new enum variants, but not all missing recursive fields. Strong signals include tests involving higher-ranked binders, canonical goals, aliases inside consts, pattern types, dyn predicates, coroutine types, and global query caching with fresh or erased regions.
