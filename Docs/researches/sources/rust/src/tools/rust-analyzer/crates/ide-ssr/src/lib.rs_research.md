# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/lib.rs

## Purpose
This is the public entry point for rust-analyzer structural search and replace. It documents SSR syntax, wires internal modules together, exports the public error/comment/match types, and implements `MatchFinder`, the main object callers use to add rules, find matches, and produce edits.

## Important APIs/data structures
`SsrRule` stores raw search and replacement patterns plus parsed rule variants. `SsrPattern` stores search-only parsed variants. `SsrMatches` wraps a vector of `Match` and can flatten nested placeholder matches. `MatchFinder<'db>` owns `Semantics`, resolved rules, a resolution scope, and optional range restrictions. Public constructors are `MatchFinder::in_context` and `MatchFinder::at_first_file`; public operations are `add_rule`, `add_search_pattern`, `matches`, `edits`, and `debug_where_text_equal`. `MatchDebugInfo` reports AST/pattern/debug failure data for a text snippet.

## Control flow
`in_context` attaches an edition to the lookup file, filters empty restrictions, builds semantic context, and creates a resolution scope. Adding a rule resolves every parsed rule variant in that scope. `matches` iterates resolved rules, uses `search::UsageCache`, delegates per-rule search to `search.rs`, then calls `nester::nest_and_remove_collisions`. `edits` groups matches by original file ID and converts each group to a `TextEdit` using `replacing::matches_to_edit`. Debug APIs locate exact snippet text occurrences, walk syntax nodes and macro expansions at those ranges, and call matching with failure-reason recording enabled.

## Dependencies
The file depends on local modules `fragments`, `from_comment`, `matching`, `nester`, `parsing`, `replacing`, `resolving`, `search`, and `errors`. External dependencies include `hir::Semantics`, `ide_db` root database, source roots, file IDs/ranges, `TextEdit`, and `syntax` AST/syntax nodes.

## Integration points
SSR commands and assists instantiate `MatchFinder`, parse rules via `FromStr` impls in `parsing.rs`, and consume `TextEdit` results. `ssr_from_comment` is re-exported for comment-based assists. Search-only consumers can add `SsrPattern` and inspect `Match` values without replacement templates.

## Risks
Correctness depends on consistent file ID conversion between editioned and base file IDs. Rule order matters because earlier rules take precedence during nesting/collision removal. Empty range restrictions are silently dropped. Debug traversal through macro expansions must keep restrict ranges correct to avoid reporting generated-code matches as source matches.

## Test/build signals
The listed files expose two visible test hooks: `#[cfg(test)] mod tests` in this file and the local `parse_match_replace` unit test in `matching.rs`. Build signals include successful compilation of all internal modules, public re-exports, and the `MatchFinder` API against `hir`, `ide_db`, and `syntax`.
