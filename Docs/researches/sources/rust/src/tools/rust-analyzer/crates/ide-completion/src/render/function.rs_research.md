# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/function.rs

## Purpose

`render/function.rs` renders functions and methods, including call snippets, parameter placeholders, semicolon/comma completion, return-type relevance, trait metadata, method receiver handling, and function-pointer suppression.

## Important APIs/Data Structures

- `FuncKind` distinguishes free-function path completions from dot-access method completions.
- `render_fn` and `render_method` are the public entry points.
- `add_call_parens` appends call syntax and snippet placeholders.
- `compute_return_type_match` classifies assoc functions as direct constructors, constructors, builders, or other.
- `detail`, `detail_full`, `params_display`, and `params` format function signatures and decide whether snippet call arguments should be inserted.

## Control Flow

Both public entry points call private `render`. Rendering computes the completion label from the local name or HIR function name, determines function vs method symbol kind, gathers return type, assoc-item trait information, and whether call parentheses can be completed. It computes relevance against either the return type or the function type depending on whether a call will be inserted. It then attaches docs, deprecation, detail text, lookup text, optional call snippet, imports or trait name, and doc aliases.

`add_call_parens` creates `name()$0`, `name(${1:arg})$0`, or `name($0)` depending on config and params. It may insert `;` or `,` for unit-returning calls based on `CompleteSemicolon`.

## Dependencies

This renderer depends on HIR function metadata (`self_param`, `ret_type`, `params_without_self`, `assoc_fn_params`, async/const/unsafe flags), `SnippetCap`, `CallableSnippets`, `CompletionContext`, `DotAccess`, `PathCompletionCtx`, shared render relevance helpers, and `itertools`/`stdx` formatting helpers.

## Integration Points

`render.rs` delegates `ScopeDef::Function` path resolutions here. Dot-completion code uses `render_method`. The builder produced here feeds the same completion list and resolve-edit machinery as other item kinds, including import insertion when `RenderContext.import_to_add` is set.

## Risks

- Snippet placeholder generation must preserve valid tabstop order, escaped raw identifiers, self parameters, and named parameters with leading underscores.
- Function-pointer expected types intentionally suppress call parentheses; regressions can turn value completions into calls.
- Unit-return semicolon insertion is sensitive to syntactic context.
- Return-type relevance influences ranking for constructors/builders and can reorder many method suggestions.
- Ref-match edits for methods depend on receiver source ranges.

## Test/Build Signals

Inline tests cover parentheses insertion, argument snippets, suppressing snippets, reference argument prefixes, assoc/self parameters, semicolon behavior, function-pointer contexts, and method edits. Wider signals come from `render.rs` relevance tests and completion edit tests through `tests.rs`.
