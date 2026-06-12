# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/item_list/trait_impl.rs

## Purpose

This file implements completion of missing associated items inside `impl Trait for Type` blocks. It turns required trait functions, associated types, and associated constants into completion items that replace the partially typed item header or name reference with an impl-ready stub.

It supports both item-keyword contexts such as `fn f$0`, `type T$0`, and `const C$0`, and bare name-reference contexts directly inside a trait impl body. It also handles async trait methods, macro-expanded trait items, path/generic substitution from the trait into the impl, and snippet versus non-snippet insertion behavior.

## Important APIs/Data Structures

The public entry points are `complete_trait_impl_const`, `complete_trait_impl_type_alias`, `complete_trait_impl_fn`, and `complete_trait_impl_item_by_name`. These are thin dispatchers into `complete_trait_impl_name` or `complete_trait_impl` with an `ImplCompletionKind`.

`ImplCompletionKind` selects whether to offer all missing items or only functions, type aliases, or constants. `AsyncSugaring` records whether a trait method should be emitted as plain, async, desugared `impl Future`, or resugared async syntax.

Important helper APIs include `get_missing_assoc_items` from `ide_db::traits`, `PathTransform::trait_impl` for substituting trait generics into the concrete impl, `SyntaxEditor` for stripping attrs/docs and rewriting async signatures, and `TextEdit::replace` for replacing the source range selected by completion analysis.

## Control Flow

For keyword-style completions, `complete_trait_impl_name` finds the associated item syntax around the cursor, maps it back to original syntax, derives a replacement range that excludes leading comments, whitespace, and attrs, climbs to the containing `ast::Impl`, and calls `complete_trait_impl`.

For bare name completions, `complete_trait_impl_item_by_name` first requires a trivial unqualified path, then uses the optional `ast::Impl` from context and replaces either the original name-ref range or the current source range.

`complete_trait_impl` resolves the impl to HIR, asks for missing associated items, filters unstable/hidden items through `ctx.check_stability_and_hidden`, and dispatches to `add_function_impl`, `add_type_alias_impl`, or `add_const_impl`. Function completions may emit multiple variants for async/Future sugar. Each item builder sets exact-name relevance and documentation, then inserts either a snippet with `$0` inside the body/value slot or a simpler text edit when snippets are disabled.

## Dependencies

The module depends on HIR for associated items, impl resolution, names, docs, macro file ids, and expansion span maps. It depends on syntax AST editing traits for manipulating functions, consts, type aliases, attrs, docs, generic params, where clauses, and token positions. It also depends on `ide_db` utilities for missing trait items, path transformation, macro expansion prettification, and text edits.

Within `ide-completion`, it consumes `CompletionContext`, `CompletionItem`, `CompletionItemKind`, `CompletionRelevance`, `Completions`, and `PathCompletionCtx`.

## Integration Points

This file integrates with item-list completion dispatch for trait impl bodies. It relies on `CompletionContext` to provide semantic mapping between expanded and original syntax, the current database, snippet capability, edition, crate, and visibility/stability policy.

Rendered completion items are added to the shared `Completions` accumulator and are expected to coexist with ordinary item, keyword, and path completions. Macro-generated trait items are supported by prettifying expanded syntax before extracting function or const declarations.

## Risks

The main risk is incorrect source-range replacement, especially around comments, attrs, partially typed keywords, and proc-macro-expanded impls. Path transformation is another high-risk area: trait generics, lifetimes, GAT parameters, where clauses, and nested macro paths all need to be preserved or substituted correctly. The file contains an explicit FIXME that paths in nested macros are not handled well.

Async handling is heuristic for resugaring `impl Future<Output = T>` into `async fn`, so unusual future bounds or output forms may not convert perfectly. Formatting of generated macro-derived signatures can lose whitespace, which is visible in tests.

## Test/Build Signals

The embedded tests cover no-completion zones inside existing function/const/type bodies, direct impl-body completion, keyword-prefix completion, functions with generics and where clauses, associated types and consts, comments/attrs stripping, generic substitution in parameters/returns/consts, GAT generics, macro-generated trait items, async/desugared Future forms, and proc-macro attribute contexts.

A focused verification command would be the rust-analyzer `ide-completion` test target filtered to `trait_impl`, plus broader completion tests because this code shares `CompletionContext` source mapping and snippet insertion with other completion producers.
