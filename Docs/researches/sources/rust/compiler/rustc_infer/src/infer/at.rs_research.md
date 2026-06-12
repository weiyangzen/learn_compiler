# Research: sources/rust/compiler/rustc_infer/src/infer/at.rs

## Purpose

This file provides the ergonomic `infcx.at(cause, param_env)` interface for relating types, regions, constants, and generic arguments with consistent diagnostic context.

## Important APIs/Data Structures

`At<'a, 'tcx>` stores an `InferCtxt`, `ObligationCause`, and `ParamEnv`. `DefineOpaqueTypes` controls whether opaque types are defined or treated opaquely. Main methods are `sup`, `sub`, `eq`, `eq_trace`, `relate`, `lub`, and `goals_to_obligations`. `ToTrace` converts related values into `TypeTrace`.

## Control Flow

`InferCtxt::at` builds an `At`. Relation methods choose between the next trait solver path via `NextSolverRelate::relate` and the existing `TypeRelating` path. The old path constructs a relation operation with variance, relates values, and returns obligations. `lub` delegates to `LatticeOp`. `fork` and `fork_with_typing_mode` clone inference state, with the latter clearing typing-mode-sensitive caches.

## Dependencies

The file depends on relation modules, lattice operations, `rustc_middle` type structures, trait obligations, solver goals, and inference context internals.

## Integration Points

Callers across type checking and trait solving use `At` for subtyping, supertyping, equality, and least-upper-bound operations while preserving expected/actual diagnostics.

## Risks

Variance direction is subtle: `sup` enforces actual subtype expected, while `sub` enforces expected subtype actual. Cache handling in forks must avoid stale typing-mode results. The next-solver and old-solver paths must stay behaviorally aligned.

## Test/Build Signals

Signals are type-checking and trait-solving tests, obligation counts, diagnostics using expected/found traces, and next-trait-solver comparison runs.
