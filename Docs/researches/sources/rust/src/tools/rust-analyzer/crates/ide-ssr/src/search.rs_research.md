# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/search.rs

## Purpose
This file finds candidate syntax nodes for resolved SSR rules and delegates exact matching to `matching.rs`. It optimizes path-based rules through usage search and falls back to recursive syntax scanning when no usable path anchor exists.

## Important APIs/data structures
`UsageCache` stores small `(Definition, UsageSearchResult)` pairs to avoid repeated `find_usages` calls across parsed variants of the same rule. `MatchFinder` gains crate-internal methods such as `find_matches_for_rule`, `find_matches_for_pattern_tree`, `find_nodes_to_match`, `find_usages`, `search_scope`, `slow_scan`, `slow_scan_node`, `try_add_match`, and `within_range_restrictions`.

## Control flow
`find_matches_for_rule` restricts patterns containing `self` to the current function, slow-scans patterns without a usable path, or searches by the best resolved path. Path-based search converts a `ResolvedPath` to a `Definition`, searches local-root files or selected files, maps usage ranges back to syntax nodes at the proper ancestor depth, skips unsupported `use` ancestors, and tries exact matching. Slow scan walks local-root files or range-restricted files recursively, tries each node, expands macro calls, and scans expansion nodes constrained to tokens originating from the macro call's token tree.

## Dependencies
The file depends on `hir::FileRange`, `ide_db` local roots, source database access, `Definition`, `SearchScope`, `UsageSearchResult`, `FxHashSet`, `syntax` AST nodes/kinds, and local resolved pattern/path/rule plus matcher APIs.

## Integration points
`MatchFinder::matches` calls this module for every rule. It feeds flat `Match` values to `nester.rs`. Range restrictions come from `MatchFinder::in_context` selections. Usage search integrates SSR with rust-analyzer's definition/usages engine for performance and semantic precision.

## Risks
Slow scan can be expensive for non-path patterns. Path anchor selection chooses the longest non-builtin resolved path, which is heuristic and may not be the most selective in all scopes. `use` declarations are excluded because partial replacement in grouped imports is not handled. Macro expansion scanning must prevent matches originating from macro definitions, and errors there could edit generated or wrong source ranges. Local-root search intentionally excludes external dependencies.

## Test/build signals
Visible test/build signals include the crate test module declared in `lib.rs` and the `matching.rs` local end-to-end test that calls `MatchFinder::matches` through this search layer. Performance-sensitive behavior is tied to whether path-heavy patterns use `Definition::usages` instead of full slow scans.
