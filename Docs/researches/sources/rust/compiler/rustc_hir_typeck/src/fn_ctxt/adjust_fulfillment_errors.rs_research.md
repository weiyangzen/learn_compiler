# Research: sources/rust/compiler/rustc_hir_typeck/src/fn_ctxt/adjust_fulfillment_errors.rs

## Purpose

`adjust_fulfillment_errors.rs` refines trait fulfillment error locations for obligations that originate from expressions or HIR types. Instead of leaving an error span on a whole call, path, struct literal, or generic predicate, it tries to identify the specific generic argument, function argument, receiver, field, tuple element, constructor argument, or nested expression responsible for the unsatisfied predicate.

The file is diagnostic-focused: it mutates `traits::FulfillmentError` cause spans and cause codes, returning `true` when a more precise location was found.

## Important APIs and Data Structures

- `FnCtxt::adjust_fulfillment_error_for_expr_obligation()` is the public entry point in this file. It handles `WhereClauseInExpr` and `HostEffectInExpr` cause codes, finds the original uninstantiated predicate, chooses likely generic parameters to blame, and dispatches based on the HIR node.
- `ClauseFlavor` distinguishes normal predicates from const/host-effect predicates.
- `ParamTerm` abstracts type and const generic parameters and exposes their generic index.
- `point_at_expr_if_possible()` handles call expressions, paths, method calls, and struct literals.
- `point_at_path_if_possible()` and `point_at_generic_if_possible()` map a generic parameter back to a path segment's explicit generic argument span.
- `find_ambiguous_parameter_in()` handles ambiguity errors by looking for an inference variable whose origin maps back to an item generic parameter.
- `blame_specific_arg_if_possible()` maps a predicate parameter to a unique function argument or method receiver, then optionally refines inside that expression.
- `blame_specific_expr_if_possible()` and its helpers recursively drill into expressions using derived obligation chains.
- `point_at_field_if_possible()`, `find_param_in_ty()`, and `is_iterator_singleton()` are local utilities for selecting unique fields, generic references, and unambiguous drill-down targets.

Key data structures include `traits::FulfillmentError<'tcx>`, `ObligationCauseCode<'tcx>`, `ty::ClauseKind`, `ty::GenericArg<'tcx>`, HIR `Expr`, `QPath`, and `PathSegment`.

## Control Flow

The entry point first peels derived cause codes and accepts only `WhereClauseInExpr` or `HostEffectInExpr`. It retrieves the corresponding uninstantiated predicate from either `predicates_of(def_id)` or `const_conditions(def_id)`, extracts the predicate's generic arguments, and records the predicate self type when applicable.

It then chooses candidate generic parameters in priority order. Local generics of the called item are preferred, non-local generics are fallback candidates, and `Self` is considered last. For ambiguity errors, this strategy is replaced by `find_ambiguous_parameter_in()`, which searches the root obligation predicate for inference variables tied to item parameters.

For expression nodes, `point_at_expr_if_possible()` attempts several increasingly indirect strategies. Function calls first try the callee path for predicate self type, then unique argument blame, then generic path arguments. Path expressions are redirected to their parent call when the path is the callee. Method calls try method turbofish segments, function-argument style blame including receiver mapping, and receiver span fallback for `Self`. Struct literals try to identify a unique field that references the blamed parameter, then fall back to path generics.

The recursive expression-refinement path begins when an argument has already been selected. `blame_specific_expr_if_possible()` follows `ImplDerived` obligation chains and calls `blame_specific_part_of_expr_corresponding_to_generic_param()`. That helper knows how to drill through references, tuples, struct literals, and tuple/variant constructor calls when exactly one component carries the target generic parameter. It returns either a fully refined expression or the deepest partial expression that could be justified.

## Dependencies

This file depends on HIR expression and path shapes, rustc type structures, trait fulfillment error data, `ObligationCauseCode`, generic parameter metadata from `TyCtxt`, and `FnCtxt` services such as `typeck_results`, `tcx`, and HIR parent/node lookup.

It relies on `tcx.predicates_of()`, `tcx.const_conditions()`, `tcx.generics_of()`, `tcx.type_of()`, `tcx.adt_def()`, `tcx.impl_opt_trait_ref()`, `tcx.predicates_of()` for impls, qpath resolution from `typeck_results`, and span utilities such as `find_ancestor_in_same_ctxt()`.

## Integration Points

`fn_ctxt/_impl.rs` calls this logic through fulfillment error reporting paths, especially `select_obligations_where_possible()` and `report_ambiguity_errors()`. `fallback.rs` also uses `adjust_fulfillment_error_for_expr_obligation()` before emitting never-fallback migration lints so the reported obligation span is more useful.

The output feeds rustc diagnostics by mutating `error.obligation.cause.span` and, for selected arguments, wrapping the cause code in `ObligationCauseCode::FunctionArg`. It integrates with function calls, method calls, struct literal checking, path generic syntax, derived impl obligations, trait aliases, and host-effect predicates.

## Risks

This code is intentionally heuristic. It often proceeds only when there is exactly one plausible parameter, field, tuple element, or constructor argument. That avoids misleading spans but can miss useful refinements for types where a parameter appears multiple times.

Several cases explicitly do not handle type aliases, generic function calls inside the recursive drill-down path, or multiple matching fields/arguments. Path and segment indexing is sensitive to elided lifetimes and turbofish syntax; `point_at_generic_if_possible()` adjusts indexes when lifetime args are elided but explicit type/const args are present.

The method-call `predicate_self_type_to_point_at` branch contains a noted hack: it may point at method turbofish segments while remapping the cause code as a function-argument obligation. Changes there can affect diagnostic wording and downstream error rendering. Span changes must preserve macro hygiene and same-context ancestry to avoid pointing at invalid source.

## Test/Build Signals

Build signals include successful compilation against trait selection error types, HIR path/expression APIs, and type visitor traits. Diagnostic tests should cover where-clause obligations on function calls, methods, paths, struct literals, type paths, host-effect obligations, ambiguous generic inference, elided lifetimes in turbofish spans, and `Self` parameters on paths and receivers.

Regression tests should include nested derived obligations through tuples, references, struct literals, tuple struct constructors, enum variant constructors, trait aliases, macro-expanded spans, and cases where generic parameters appear multiple times. Useful negative tests are type aliases and multi-field matches, where the implementation should conservatively keep a broader span instead of producing a misleading one.
