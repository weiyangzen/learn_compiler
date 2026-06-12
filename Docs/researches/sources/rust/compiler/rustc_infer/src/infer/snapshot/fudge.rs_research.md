# Research: sources/rust/compiler/rustc_infer/src/infer/snapshot/fudge.rs

## Purpose
This file implements `InferCtxt::fudge_inference_if_ok`, a controlled snapshot trick used to derive helpful expected types without committing the inference side effects produced while deriving them.

## Important APIs/Data Structures
`fudge_inference_if_ok` is the public method. `SnapshotVarData` records the ranges and origins of region, type, int, float, and const inference variables created during the snapshot. `InferenceFudger` is a `TypeFolder` that replaces references to rolled-back snapshot variables with fresh live variables of the corresponding kind.

## Control Flow
The method records variable lengths, opens a probe snapshot, runs the caller closure, captures all variables created during the snapshot, and resolves variables in the returned value as far as possible. The probe then rolls back. Outside the snapshot, `fudge_inference` folds the returned value and recreates any now-popped variables as fresh variables with preserved origins. If no snapshot variables were created, it returns the value unchanged.

## Dependencies
The file depends on snapshot/unification table APIs from `rustc_data_structures`, inference origins from type and const variable modules, region variable origins, and type folding from `rustc_middle::ty`.

## Integration Points
The main integration point is expected-type propagation, especially function and constructor calls where temporary unification can reveal useful argument expectations. It uses `InferCtxt::probe`, `resolve_vars_if_possible`, and the variable creation APIs for each inference variable class.

## Risks
The approach intentionally discards constraints from the probe while keeping a shape derived from them. It is sound only because the resulting expectation is advisory and later checks still validate actual types. Incorrectly preserving popped variables would create dangling inference references; forgetting origins would degrade diagnostics.

## Test/Build Signals
Signals include function-call expectation and coercion tests, diagnostics around expected argument types, snapshot rollback tests, and compiler bootstrap. No tests are defined directly in this file.
