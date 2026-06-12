# Research: sources/rust/compiler/rustc_infer/src/infer/type_variable.rs

## Purpose
This file implements storage and union-find behavior for type inference variables. It tracks variable origins, equality relations, subtype-related diagnostic relations, known values, and universe constraints.

## Important APIs/Data Structures
`TypeVariableStorage` owns origin data, `eq_relations`, and `sub_unification_table`. `TypeVariableTable` is the logged mutation view. `TypeVariableOrigin`, `FloatVariableOrigin`, `TypeVariableData`, and `TypeVariableValue` carry diagnostics and known/unknown state. `TyVidEqKey` and `TyVidSubKey` are unification keys. `UndoLog` wraps equality and subtype union-find undo entries.

## Control Flow
`new_var` allocates a type variable in both equality and subtype tables and records its origin. `equate` unions variables for equality and also unions the subtype diagnostic table. `sub_unify` records that two variables are related by subtyping without direction. `instantiate` writes a known non-variable type to the equality root. `probe`, `root_var`, and `sub_unification_table_root_var` query current state. Rollback reverses table mutations and `finalize_rollback` truncates origin metadata after variables are popped.

## Dependencies
The file depends on `rustc_data_structures` unification and snapshot-vector undo support, `IndexVec`, HIR and `DefId` diagnostics metadata, and `InferCtxtUndoLogs`.

## Integration Points
Generalization and type relations instantiate, equate, and probe type variables through this table. Ambiguity diagnostics use subtype-related roots to connect unresolved variables to user-facing suggestions. Snapshot and fudge logic query variable counts and origins.

## Risks
Known-known unification is considered a bug because callers should structurally relate the known types instead. Universe merging must use the minimum universe for unknown variables. The subtype table intentionally loses direction, so it is diagnostic-only and must not drive semantic subtyping decisions.

## Test/Build Signals
Signals include inference variable resolution tests, ambiguity diagnostics, subtyping relations, snapshot rollback tests, and any test that checks universe-related inference failures.
