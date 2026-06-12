# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/infer/type_variable.rs

## Purpose

This file stores and manages type inference variables for the next trait solver. It maintains one union table for equality/known values and another for subtype-related variable groups used by diagnostics and ambiguity reporting.

## Important APIs and Data Structures

- `TypeVariableStorage<'db>` owns `eq_relations` and `sub_unification_table`.
- `TypeVariableTable<'_, 'db>` is the mutation API with an attached undo log.
- `TypeVariableValue<'db>` is either `Known { value: Ty<'db> }` or `Unknown { universe }`.
- `TyVidEqKey<'db>` and `TyVidSubKey` are unification keys for equality and subtype tables.
- `TypeVariableSubValue` stores a diagnostic span for subtype-related groups.
- `UndoLog<'db>` wraps equality and subtype table undo records.

## Control Flow

New variables are created in both union tables with the same `TyVid`. Equality through `equate` unions both the equality and subtype tables. `sub_unify` unions only the subtype table. `instantiate` finds the equality root, checks it is still unknown and not being set to another type variable, then stores a known type in the equality table. `probe` reads the current equality value, while `root_var` and `sub_unification_table_root_var` expose union roots for equality and subtype-related groups.

Universe merging happens in `UnifyValue for TypeVariableValue`: unknown/unknown unification keeps the minimum universe because the final value must be nameable by both variables. Known/unknown unification keeps the known value. Known/known unification panics because concrete types should be recursively related instead.

## Dependencies

The file depends on `ena` snapshot/unification tables, `rustc_type_ir::TyVid` and `UniverseIndex`, local `Ty`, `Span`, `InferCtxtUndoLogs`, and `iter_idx_range`.

## Integration Points

`InferCtxt` creates, probes, instantiates, and equates type variables through `TypeVariableTable`. Generalization uses spans, roots, universes, and known values from this storage. Snapshot rollback reverses table mutations through the unified undo log. Fudging uses `vars_since_snapshot` to recreate variables created inside rolled-back probes.

## Risks

The equality and subtype tables must remain index-aligned. Instantiating a variable with another type variable is disallowed; callers must equate variables instead. Known/known unification panics, so relation code must compare known values structurally before unioning. The subtype table deliberately loses direction, making it suitable for diagnostics but not for semantic subtyping.

## Test and Build Signals

Signals include new variable creation in matching tables, equality unifying both tables, subtyping unifying only diagnostic groups, rollback restoring table state, universe minima after unknown/unknown unions, and unresolved-variable enumeration excluding known values.
