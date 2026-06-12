# Research: sources/rust/compiler/rustc_trait_selection/src/error_reporting/infer/need_type_info.rs

## Purpose
This module reports "type annotations needed" diagnostics for unresolved type or const inference variables. It finds the most useful source location for an annotation and builds structured suggestions for let bindings, closure parameters/returns, generic arguments, and fully qualified method calls.

## Important APIs/Data Structures
`TypeAnnotationNeeded` maps inference failures to error codes E0282, E0283, and E0284.

`InferenceDiagnosticsData` stores the unresolved argument name, optional span, kind, and optional parent data. `InferenceDiagnosticsParentData` records the declaring parent definition. `UnderspecifiedArgKind` distinguishes type arguments from const arguments.

`ClosureEraser` folds types for display, replacing irrelevant known substructure with fresh inference variables and rendering closures as function pointer-like types.

`InferSource` and `InferSourceKind` describe candidate annotation sites: let bindings, closure args, generic args, fully qualified method calls, and closure returns.

`FindInferSourceVisitor` walks HIR bodies, ranks candidates by cost, and keeps the best source.

Important `TypeErrCtxt` methods are `extract_inference_diagnostics_data`, `emit_inference_failure_err`, and `emit_inference_failure_err_with_type_hint`.

## Control Flow
`emit_inference_failure_err` delegates to `emit_inference_failure_err_with_type_hint`. That method resolves the failing term, extracts display data, obtains typeck results, visits the owning body with `FindInferSourceVisitor`, and falls back to `bad_inference_failure_err` if no useful source is found.

The visitor scans locals, closure parameters, calls, paths, struct expressions, method calls, and closure returns. It identifies generic arguments containing the target inference variable, ignores sources from macro expansion, ranks sources by type complexity and source kind, and prefers earlier lower-cost annotations.

Once a source is selected, the reporter emits one of `AnnotationRequired`, `AmbiguousImpl`, or `AmbiguousReturn`, adding subdiagnostics or multipart suggestions. Examples include inserting `: Type` after a binding or closure arg, adding turbofish/generic args, rewriting a trait method call to fully qualified syntax, and adding closure return types.

## Dependencies
The module depends on `rustc_errors`, `rustc_hir`, `rustc_middle`, `rustc_span`, and tracing. It uses `TypeErrCtxt`, `InferCtxt`, `TyOrConstInferVar`, `Highlighted` from nice-region diagnostics, and diagnostic structs from `crate::errors`.

## Integration Points
`infer/mod.rs` exposes this as `pub mod need_type_info`, and inference/type checking code calls the `TypeErrCtxt` methods here when type or const variables remain unresolved. It relies on `TypeckResults` to map HIR nodes to inferred types, generic args, adjustments, and method definitions.

The module also integrates with diagnostic item recognition, notably special-casing `Iterator::collect` and `?`/`Try` contexts to suggest `Vec<_>`, `Option<_>`, or `Result<_, _>`.

## Risks
Choosing the wrong source can produce misleading annotations. The ranking heuristic trades readability against proximity and can regress diagnostics when new HIR forms are added. Suggestions must avoid macro expansion spans and unnameable types such as closures, coroutines, and most opaque types. Fully qualified method suggestions depend on receiver adjustments and can be invalid if borrow/deref handling is wrong.

## Test/Build Signals
Build signals require diagnostic structs such as `AnnotationRequired`, `AmbiguousImpl`, `AmbiguousReturn`, `SourceKindSubdiag`, and `SourceKindMultiSuggestion` to match this file. UI tests for E0282/E0283/E0284 and `need_type_info` cases are the expected behavioral coverage.
