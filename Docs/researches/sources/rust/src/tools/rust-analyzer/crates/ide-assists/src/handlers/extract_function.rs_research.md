# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_function.rs

## Purpose

This file implements the `extract_function` assist. It converts a selected expression, statement, statement span, or comment-inclusive block region into a new function or method, replaces the original selection with a call, and preserves relevant semantics such as parameters, mutable/reference passing, return values, tail expressions, async/const/unsafe modifiers, generic parameters, selected inherited attributes, and external control flow.

## Important APIs and Data Structures

The entry point is `pub(crate) fn extract_function`, registered as a grouped refactor under `GroupLabel("Extract into...")`. It uses `AssistContext`, `SyntaxEditor`, HIR semantic APIs, import insertion helpers, and syntax factories.

`FunctionBody` represents the extraction target as either a single `Expr` or a `Span` inside an `ast::StmtList` with an inclusive element range and text range. `Function` aggregates the generated function name, optional `self` parameter, computed params, control-flow strategy, return type, body, outliving locals, tail-expression state, and `ContainerInfo`.

Parameter handling is modeled by `Param` and `ParamKind` (`Value`, `MutValue`, `SharedRef`, `MutRef`). Return shape is modeled by `RetType` and `FunType`. Control-flow extraction is modeled by `ControlFlow`, `FlowKind` (`Return`, `Try`, `Break`, `Continue`), `TryKind`, and `FlowHandler`, which decides how the new function and call site encode external flow.

Other important helpers include `extraction_target`, `make_function_name`, `FunctionBody::analyze`, `analyze_container`, `external_control_flow`, `extracted_function_params`, `make_call`, `format_function`, `make_body`, `rewrite_body_segment`, `fix_param_usages`, and `update_external_control_flow`.

## Control Flow

The assist trims the selection, rejects empty selections, brace-only selections, and comment-only covering elements, then derives a `FunctionBody`. Target detection supports complete expressions, expression/let statements, statement-list spans, and whole block expressions while rejecting item statements.

The body is semantically analyzed to find locals used in the selected range and an optional `self` parameter. If `self` is present, the extraction anchor becomes a method; otherwise it is a free function. `node_to_insert_after` chooses the insertion point, with special handling for trait impls by locating a non-trait impl for the same type when extracting method bodies.

The container analysis discovers whether the surrounding context is const, async-capable through body control flow, inside a loop, inside a trait, and which generic parameter lists, where clauses, and inheritable attributes (`track_caller`, `cfg`) may apply. Return type and external control flow are computed separately. Outliving locals defined in the body but used afterward become return values or tuple returns.

When building the edit, the assist computes parameters from used locals defined outside the body. It chooses by-value, by-mut-value, shared-reference, or mutable-reference passing based on later usages, copy-ness, reference-ness, loop context, and exclusive access detection. It generates a unique function name, constructs a call expression, formats the extracted function, wraps it in an impl when extracting a method for an ADT outside an existing impl wrapper, optionally inserts `ControlFlow` imports, replaces the original selection with the call, and inserts the new function after the chosen anchor.

## Dependencies

The implementation depends heavily on HIR semantic analysis (`Local`, `TypeInfo`, `TypeParam`, `ModuleDef`, `PathResolution`, `Semantics`), usage search (`Definition::Local(...).usages`, `SearchScope::single_file`, `ReferenceCategory`), syntax traversal helpers (`preorder_expr`, `for_each_tail_expr`, `walk_pat`, `walk_patterns_in_expr`), syntax construction/editing (`SyntaxFactory`, `SyntaxEditor`, `AstNodeEdit`, `IndentLevel`), import insertion (`ImportScope`, `insert_use_with_editor`, `mod_path_to_ast_with_factory`), and `FamousDefs` for `core::ops::ControlFlow`.

It also uses `generate_impl_with_item` from assist utilities, `itertools` for sorting/unique iteration, `either::Either` for expression/span handling, and `FxIndexSet` to preserve deterministic local ordering.

## Integration Points

This assist is deeply integrated with rust-analyzer's semantic layer. It uses local usage search to decide both parameters and return bindings, type display APIs to render function signatures in the current module, method resolution to infer exclusive self/receiver access, and path resolution to carry only required type generics and where predicates.

It integrates with assist snippet support by adding a tabstop around the generated function name area. It also interacts with import insertion when extracted break/continue flow requires `ControlFlow`. For trait method extraction, `make_this_param` can convert `self` use into a `this: &impl Trait` style parameter for free-function extraction from trait contexts.

## Risks

The file includes several explicit `FIXME` notes. Mutable/reference analysis is heuristic and based on IDE reference categories plus syntax/method receiver checks rather than a dedicated borrow analysis. Macro handling is limited: locals defined inside macros are ignored, and exclusive access inside macro expressions is unknown. `TryKind` identifies `Option` and `Result` by type name, with a noted risk around user-defined types named the same.

External control flow has unsupported combinations: try plus break/continue, return plus break/continue, and simultaneous break and continue can make the assist inapplicable. Generic support intentionally excludes const and lifetime params from generated generic parameter lists. Import/type rendering can fall back to `_` when source-code display fails. Edits are complex and sensitive to indentation, tail-expression detection, match-arm comma handling, and nested scopes/loops.

## Test and Build Signals

The test module is extensive and acts as the primary behavior specification. It covers expression and statement extraction, comments, return values and tuple returns, outliving locals, mutable/reference parameters, `self` and method extraction, trait impl behavior, break/continue/return/try control flow, async/const behavior, generic parameters and where clauses, snippets/name collision, match arms, loops, macros and not-applicable cases.

Build health depends on semantic APIs remaining stable, generated syntax round-tripping through `SyntaxEditor`, and test helpers such as `check_assist` and `check_assist_not_applicable` validating exact rewritten text. Because this is a high-blast-radius assist, regressions are likely to surface as precise text-diff failures in the local assist test suite.
