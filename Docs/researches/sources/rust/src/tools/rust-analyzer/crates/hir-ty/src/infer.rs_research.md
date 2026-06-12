# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/infer.rs

## Purpose

This file is the central type inference hub for rust-analyzer's `hir-ty` crate. It owns the entry points for inferring item bodies and anonymous consts, defines the public `InferenceResult` shape, defines diagnostics and adjustment data, and provides the mutable `InferenceContext` used by specialized inference modules. It walks lowered HIR bodies, assigns types to expressions, patterns, and bindings, records resolutions, handles coercions/casts/closures/anonymous consts, and resolves inference variables before returning stable query results.

## Important APIs/Data Structures

- `infer_query` and `infer_query_with_inspect` infer a `DefWithBodyId` and are wrapped by salsa tracked `InferenceResult::for_body`.
- `infer_anon_const_query` infers an `AnonConstId` and is wrapped by `InferenceResult::for_anon_const`.
- `infer_finalize` runs late inference phases: opaque use handling, fallback, deferred cast checks, obligation selection, closure/coroutine capture analysis, anon const merging, and final writeback.
- `InferenceDiagnostic` is the main enum for inference-time errors, including unresolved fields/methods/items, mismatched argument counts, casts, type-lowering diagnostics, generic argument errors, assignment errors, type mismatches, and solver diagnostics.
- `Adjustment`, `Adjust`, `AutoBorrow`, `PointerCast`, `PatAdjustment`, and `PatAdjust` record implicit expression and pattern conversions.
- `InferenceResult` stores method/field/variant/associated-item resolutions, tuple field access types, expression/pattern/binding types, placeholder/opaque types, diagnostics, adjustments, closure capture data, coercion casts, and anonymous const IDs.
- `ClosureData`, `CapturedPlace`, `CaptureSourceStack`, `CaptureInfo`, and `UpvarCapture` store closure capture analysis results.
- `InferenceContext` is the mutable inference engine with database handles, resolver, generic state, `InferenceTable`, lang items, feature flags, result under construction, deferred casts/calls, diagnostics, breakable contexts, return/yield state, and anon const tracking.
- `Expectation` carries downward type hints: none, exact type, castable type, and rvalue-like unsized hint.

## Control Flow

For regular bodies, `infer_query_with_inspect` builds a resolver and body store, creates an `InferenceContext`, optionally attaches an obligation inspector, collects signature information based on the body owner, then infers the root expression and mutable body information. Functions call `collect_fn`, which lowers parameter and return types, writes `self` and parameter binding types, creates return coercion state, and handles varargs. Consts/statics lower their signature type into `return_ty`; enum variant bodies synthesize the discriminant integer return type.

`infer_finalize` performs the late phases in a deliberate order. It handles opaque type uses, applies numeric/type fallback, then checks deferred explicit casts after fallback because casts are weaker hints than fallback. It selects obligations, runs closure and coroutine analysis, asserts deferred call resolutions have been drained, selects obligations again, handles opaque uses again, merges inferred anonymous const results into the owner result, and finally calls `resolve_all`.

`resolve_all` consumes the inference context and writes a clean `InferenceResult`. It finishes diagnostics, builds a `WriteBackCtxt`, resolves every stored type/substitution/adjustment/capture place completely, shrinks collections, writes tuple field access type storage, converts unresolved diagnostics through writeback, and sets `has_errors` when mismatches or resolver errors exist.

During inference, helper methods write types/resolutions, lower user-written types with diagnostic context, create body anonymous consts, resolve variants from paths, demand equality/subtyping/coercion, record type mismatches, register sized obligations, and expose lang item helpers such as box, range, and `VaList`.

## Dependencies

This file coordinates nearly all inference submodules: `autoderef`, `callee`, `cast`, `closure`, `coerce`, `diagnostics`, `expr`, `fallback`, `mutability`, `op`, `opaques`, `pat`, `path`, `place_op`, and `unify`. It depends on `hir_def` for IDs, bodies, signatures, resolvers, attrs, lang items, and stores; `hir_expand` for names and paths; `rustc_type_ir` and the crate's `next_solver` for types, regions, consts, generic args, inference context, and obligations; `la_arena`, `indexmap`, `thin_vec`, and rustc hash collections for storage.

## Integration Points

The public integration surface is `InferenceResult::of(db, def)`, which consumers use to query inferred types and resolutions. External tools rely on `expression_types`, `pattern_types`, and `binding_types`, as comments explicitly warn. IDE features consume methods such as `method_resolution`, `field_resolution`, `variant_resolution_for_expr`, `assoc_resolutions_for_expr`, `type_of_expr_with_adjust`, `binding_mode`, `diagnostics`, and closure capture type iterators. Type lowering integrates through `TyLoweringContext`, solver integration through `InferenceTable`, and const evaluation through `create_body_anon_const` and `make_path_as_body_const`.

## Risks

This is a high-blast-radius file: any new field in `InferenceResult` must be handled in `resolve_all`, as the destructuring comments emphasize. Deferred phase ordering is semantically important; changing fallback, cast checking, obligation selection, or closure analysis order can alter inference results. The code intentionally refreshes some error types into inference variables for IDE usefulness, which can suppress or duplicate diagnostics if extended carelessly. Anonymous const merging can recursively add more consts during merge, so ownership filtering and append order matter. Several path and variant resolution branches contain FIXME diagnostics, so some erroneous paths become generic error types rather than precise diagnostics.

## Test/Build Signals

There are no direct tests in this file, but the entire rust-analyzer type inference test suite depends on it. Strong signals include successful salsa query execution for functions, consts, statics, enum variants, and anonymous consts; stable absence of unresolved inference variables in `InferenceResult`; expected diagnostics from expression/pattern tests; correct method/field/variant resolutions; and closure capture data after `closure_analyze`. Build failures usually indicate API drift in `hir_def`, `next_solver`, or inference submodules.
