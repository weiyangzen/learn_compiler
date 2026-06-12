# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer/diagnostics.rs

## Purpose

This file provides diagnostic plumbing for type lowering during inference. It wraps `TyLoweringContext` in `InferenceTyLoweringContext` so type-lowering diagnostics, path-lowering diagnostics, generated anonymous constants, and inference variables can be collected while inference code still works through mostly shared lowering APIs.

The central problem solved here is ownership: type lowering often holds a `TyLoweringContext` with references to resolver/store state, while inference still needs to accumulate diagnostics. The file encapsulates that with interior mutability in `Diagnostics`.

## Important APIs and Data Structures

- `Diagnostics(RefCell<ThinVec<InferenceDiagnostic>>)` is the collection sink. It supports `push()`, internal `push_ty_diagnostics()`, and `finish()`.
- `PathDiagnosticCallbackData<'a>` carries the HIR expression-or-pattern node and diagnostic sink into path lowering callbacks.
- `InferenceTyLoweringVarsCtx<'a, 'db>` implements `TyLoweringInferVarsCtx` for inference. It allocates type, const, and region inference variables through `InferenceTable` and records type placeholders for `TypeRefId`s.
- `InferenceTyLoweringContext<'db, 'a>` owns a wrapped `TyLoweringContext`, diagnostic sink, diagnostic source, and shared `defined_anon_consts` buffer.
- `InferenceTyLoweringContext::new(...)` constructs the underlying lowering context, attaches optional inference-variable behavior, and optionally forbids generic params after index `0` for anonymous-constant contexts.
- `at_path()` creates a `PathLoweringContext` that forwards path diagnostics as `InferenceDiagnostic::PathDiagnostic`.
- `at_path_forget_diagnostics()` creates a path lowering context whose callback drops path diagnostics.
- `forget_diagnostics()` clears diagnostics already accumulated on the wrapped `TyLoweringContext`.
- The `Drop` impl transfers deferred type-lowering diagnostics and defined anonymous constants out of the wrapped context into inference-owned sinks.

## Control Flow

Inference code constructs an `InferenceTyLoweringContext` with a database, resolver, expression store, owner ids, generic info, lifetime-elision mode, optional inference-variable context, diagnostic source, and anonymous-constant sink. The constructor builds a `TyLoweringContext`, configures inference-variable allocation, and applies anonymous-constant generic-parameter restrictions when requested.

During type lowering, callers can dereference the wrapper directly because it implements `Deref` and `DerefMut` to `TyLoweringContext`. For path-specific lowering, callers use `at_path()` so any `PathLoweringContext` diagnostic is immediately converted to an `InferenceDiagnostic::PathDiagnostic` associated with the relevant `ExprOrPatId`.

When a type reference needs an inferred placeholder, `InferenceTyLoweringVarsCtx::next_ty_var()` allocates through the inference table and stores the resulting `StoredTy` keyed by `TypeRefId` if the span identifies a type reference. Const and region variables are allocated similarly but without placeholder storage.

On drop, `InferenceTyLoweringContext` drains `ctx.diagnostics` into `Diagnostics` as `InferenceDiagnostic::TyDiagnostic { source, diag }` and appends any anonymous constants discovered by lowering to the caller's `defined_anon_consts` buffer.

## Dependencies

This file depends on lowering infrastructure from `crate::lower`, especially `TyLoweringContext`, `TyLoweringInferVarsCtx`, `PathLoweringContext`, `PathDiagnosticCallback`, lifetime-elision options, and generic-parameter forbidding reasons. It uses `InferenceTable` for allocating inference variables, `InferenceDiagnostic` and `TyLoweringDiagnostic` for diagnostic conversion, and `AnonConstId` for anonymous constant tracking.

HIR dependencies include expression store ownership, expression/pattern ids, type-reference ids, paths, and resolver references. Storage uses `ThinVec`, `FxHashMap`, `OnceCell`, and `RefCell`.

## Integration Points

- Inference lowering sites use `InferenceTyLoweringContext` instead of raw `TyLoweringContext` when diagnostics must be preserved.
- `Diagnostics::finish()` is the final drain point into inference results or callers that own the diagnostic list.
- `InferenceTyLoweringVarsCtx` bridges type lowering and the inference table so lowered types can contain inference variables.
- `at_path()` binds path diagnostics to precise expression/pattern nodes, making later diagnostic reporting source-aware.
- The drop hook is an implicit integration point: users of the wrapper rely on RAII to flush type diagnostics and anonymous constants.

## Risks

- Because diagnostic flushing happens in `Drop`, forgetting, leaking, or extending the wrapper lifetime can delay or suppress diagnostics and anonymous-constant propagation.
- `Diagnostics` uses interior mutability. The API encapsulates it, but nested lowering callbacks can still affect ordering of diagnostics.
- `at_path_forget_diagnostics()` uses a dummy expression id and a no-op callback. It is appropriate only when path diagnostics are intentionally discarded.
- `allow_using_generic_params` controls a hard lowering restriction for anonymous constants. Passing the wrong value can either reject valid generic use or allow invalid generic parameters.
- Type placeholder tracking only happens when `next_ty_var()` receives `Span::TypeRefId`; other spans will not populate `type_of_type_placeholder`.

## Test/Build Signals

There are no in-file tests. Build validation comes from inference paths that lower explicit types, paths, anonymous constants, and inferred placeholders. Useful behavioral checks include lowering invalid paths inside expressions and patterns, verifying diagnostics retain the right `ExprOrPatId`, confirming type-lowering diagnostics are flushed on context drop, checking anonymous constants are collected, and confirming type placeholders are recorded for type-reference spans.
