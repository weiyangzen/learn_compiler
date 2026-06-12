# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_function.rs

## Purpose

This file implements the large `generate_function` assist. It creates a missing free function, associated function, or method stub whose signature is inferred from an unresolved call site.

## Important APIs and Data Structures

- `generate_function` delegates to `gen_fn` for unresolved path calls and `gen_method` for unresolved method calls.
- `TargetInfo` records the target module, optional ADT metadata, insertion target, and file id.
- `FunctionBuilder` stores the generated name, generics, where clause, params, body, return type, visibility, async state, and target edition.
- `GeneratedFunctionTarget` models insertion after an item, inside an empty item list, or inside an impl.
- `AdtInfo` tracks the receiver/associated ADT and whether an inherent impl already exists.
- Generic-bound filtering uses `ParamBoundWithParams`, `WherePredWithParams`, `Graph`, and `Visitor`.

## Control Flow

For free calls, the handler finds an unresolved `ast::CallExpr` path. It resolves the qualifier, if present, to either a module, ADT, or `Self` type, and computes an insertion target. For method calls, it rejects calls that already resolve, derives the receiver ADT, locates an existing inherent impl or the ADT source, and targets either that impl or a new impl after the ADT.

`FunctionBuilder::from_call` and `from_method_call` infer parameter names and types from call arguments, infer return type from expected expression type, detect `.await` to generate `async fn`, and collect necessary generic params. Special associated `new` functions generate constructor-like bodies returning `Self`. Otherwise the body is a configured placeholder expression such as `todo!()`.

Insertion is handled by `GeneratedFunctionTarget`. It can insert a free function after the current item, inside a module/block item list, append a method to an impl, or create an impl containing the method after an ADT. Snippet annotations focus either the placeholder return type or generated body expression.

## Dependencies

The file uses extensive HIR APIs for semantic resolution, source mapping, type display, generic params, modules, ADTs, and visibility. It depends on `ide_db` helpers for editable-crate checks, name-ref classification, path transformation, source changes, snippets, and famous definitions. Syntax APIs provide AST construction and insertion. It also uses local utilities `convert_reference_type`, `expr_fill_default`, and `find_struct_impl`.

## Integration Points

The assist is registered as `generate_function` for both free-function and method generation. It integrates with cross-file editing through `FileId`, with module visibility through `calculate_necessary_visibility`, and with path rewriting through `PathTransform` when copied generic bounds move between module scopes. Existing impl discovery is shared with other assists through `find_struct_impl`.

## Risks

This handler is inference heavy. Unknown argument or return types become `_` placeholders, and path/type display failures also fall back to placeholders. Generic-bound selection is intentionally heuristic but sophisticated: it builds a dependency graph to keep bounds transitively needed by parameter and return types. The generated impl for missing methods has a FIXME noting that ADT generic params are not fully applied in one insertion path. The assist also avoids uneditable target crates and cross-crate associated function generation.

## Test and Build Signals

The test module is broad. It covers no-arg calls, call-site insertion location, modules and nested modules, cross-file module generation, argument name/type inference, casts, literals, function and method call args, references, qualified paths, impl trait and closures, duplicate names, generic params and const params, bounds and where predicates, async/await return inference, associated functions, methods, existing function rejection, and trait/impl interactions.
