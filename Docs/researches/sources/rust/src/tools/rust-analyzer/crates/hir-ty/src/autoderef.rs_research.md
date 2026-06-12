# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/autoderef.rs

## Purpose

This file implements rust-analyzer's approximation of Rust autoderef. It yields the sequence of types reachable by built-in dereference and overloaded `Deref` or `Receiver` trait dereference, while tracking obligations and recursion limits for type inference and method/field lookup.

## Important APIs/Data Structures

- `autoderef(db, env, ty)` is the public, post-analysis iterator used outside `hir-ty`.
- `AUTODEREF_RECURSION_LIMIT` caps deref chains at 20 steps.
- `TrackAutoderefSteps` abstracts either full step recording (`Vec<(Ty, AutoderefKind)>`) or count-only tracking (`usize`).
- `AutoderefKind` distinguishes builtin pointer/reference derefs from overloaded trait derefs.
- `AutoderefSnapshot` stores current state, steps, pending obligations, and recursion status.
- `AutoderefCtx` abstracts access to `InferCtxt` and `ParamEnv`.
- `GeneralAutoderef` is the configurable iterator; `Autoderef` and `InferenceContextAutoderef` are type aliases for default and inference-context-backed modes.

## Control Flow

The public `autoderef` instantiates a canonical type in a post-analysis inference context, iterates `Autoderef`, resolves remaining inference variables to error fallback types, and stops on repeated resolved types to avoid cycles.

`GeneralAutoderef::next` first yields the base type. On later calls it stops if the recursion limit is reached or the current type is an inference variable. It then tries built-in deref using `builtin_deref`, optionally including raw pointers. If the built-in result is an alias, it structurally normalizes it and records resulting obligations. If built-in deref does not apply, it tries `overloaded_deref_ty`, which checks whether the self type may implement the chosen trait, then structurally normalizes the associated target projection. Each successful step records the previous type and deref kind, updates `cur_ty`, and yields the new type with the step count.

## Dependencies

The file depends on `HirDatabase`, `ParamEnvAndCrate`, `InferenceContext`, the next-solver interner, canonical types, `InferCtxt`, obligations, trait refs, type kinds, and obligation context. It also uses `hir_def` trait/type-alias IDs and tracing debug output.

## Integration Points

Autoderef feeds method resolution, field access, place operations, MIR lowering, and any IDE query that needs receiver adjustments. `InferenceContextAutoderef` exists specifically for call sites that need mutable access to `InferenceContext` while autoderef is active. `use_receiver_trait` supports receiver-specific lookup while falling back to `Deref` language items when needed.

## Risks

The algorithm is intentionally an approximation of rustc and can diverge around newer receiver or opaque-type cases. The public wrapper replaces unresolved inference variables with error types, which is appropriate after analysis but would be lossy during inference. `structurally_normalize_ty` treats obligation evaluation errors as unreachable, so solver behavior changes could expose assumptions. The recursion limit and duplicate detection prevent runaway cycles but can truncate valid but very deep deref chains.

## Test/Build Signals

Relevant signals are method-call, field-access, autoderef, overloaded deref, raw pointer deref, and receiver trait tests across `hir-ty` and higher-level HIR. Build signals include successful compilation against next-solver APIs and language-item names.
