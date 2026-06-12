# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/nester.rs

## Purpose
This file converts a flat list of SSR matches into a replacement-safe nested structure. It removes collisions and permits nested matches only when the inner match lies fully inside a placeholder captured by an outer match.

## Important APIs/data structures
The main API is `nest_and_remove_collisions(matches, sema) -> SsrMatches`. `MatchCollector` stores accepted matches keyed by matched `SyntaxNode`. `try_add_sub_match` attempts to place a candidate match inside an existing match's placeholder `inner_matches`.

## Control flow
Matches are sorted by AST depth and then rule index, ensuring outer or higher-priority matches are considered first. For each match, `MatchCollector::add_match` rejects or nests it if the same node or an ancestor already has an accepted match; otherwise it stores it as top-level. Nested insertion rebuilds the placeholder's existing inner matches through a temporary collector so nested collisions are handled recursively. Conversion to `SsrMatches` drains the map and sorts top-level matches by file and start offset.

## Dependencies
The module depends on `hir::Semantics` for macro-aware ancestor traversal, `syntax::SyntaxNode`, `ide_db::FxHashMap`, and local `Match`/`SsrMatches` structures.

## Integration points
`MatchFinder::matches` calls this after all search candidates have been matched. `replacing.rs` relies on the resulting structure to apply top-level edits without overlapping ranges and to apply inner edits only inside placeholder text during rendering.

## Risks
The algorithm assumes sorted depth/rule priority is sufficient for deterministic conflict handling. Inner matches are admitted only if contained in a placeholder range, so valid-looking nested transformations outside placeholders are intentionally discarded. Map keying by `SyntaxNode` and macro-aware ancestor traversal must remain compatible with syntax node identity across expansions.

## Test/build signals
The main visible signal in the listed files is successful integration with `MatchFinder::matches`, which always routes flat matches through this module before replacement. Build failures would surface if `Match` or `PlaceholderMatch` fields change; behavioral regressions would appear as overlapping edit ranges or lost nested placeholder edits in crate-level tests.
