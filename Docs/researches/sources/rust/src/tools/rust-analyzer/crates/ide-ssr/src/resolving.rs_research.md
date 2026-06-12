# Research: sources/rust/src/tools/rust-analyzer/crates/ide-ssr/src/resolving.rs

## Purpose
This file resolves semantic paths inside parsed SSR patterns and templates. It records which syntax paths correspond to HIR definitions, detects UFCS associated-function calls that can match method calls, and defines the scope used for path lookup.

## Important APIs/data structures
`ResolutionScope` stores a `hir::SemanticsScope` and a representative syntax node for the invocation point. `ResolvedRule` pairs resolved search and optional template patterns with rule index. `ResolvedPattern` stores placeholder maps, syntax node, resolved paths, UFCS call info, and whether the pattern contains `self`. `ResolvedPath` stores `hir::PathResolution` plus syntax depth. `UfcsCallInfo` stores the call expression, resolved `hir::Function`, and optional qualifier type.

## Control flow
`ResolvedRule::new` attaches the database and resolves template and pattern trees through `Resolver`. `Resolver::resolve_pattern_tree` recursively resolves eligible paths, then derives UFCS call records from resolved function paths whose functions are associated items. `resolve` avoids resolving `Self`, paths containing type arguments in qualifiers, and paths containing placeholders outside type arguments; it records acceptable path resolutions and otherwise descends. `ResolutionScope::new` parses the invocation file, selects a syntax node suitable for local name resolution, and asks semantics for scope. `resolve_path` first tries speculative resolution of the whole path, then resolves a qualifier ADT and searches associated items by segment name.

## Dependencies
The module depends on `hir` path resolution, associated item APIs, type candidate iteration, semantic scopes, file positions, and database attachment. It uses `syntax` AST path/call/generic APIs and `ide_db::FxHashMap`. It consumes parsed placeholders and emits data used by matching and search.

## Integration points
`MatchFinder::add_rule` and `add_search_pattern` resolve parsed rules before searching. `search.rs` uses resolved paths to find usages efficiently and special-case `self`. `matching.rs` uses resolved paths for semantic path equality and UFCS-to-method matching. `replacing.rs` uses rendered path information generated from resolved template paths.

## Risks
Resolution is sensitive to cursor location; `pick_node_for_resolution` works around statement/name nodes but may still choose an unexpected scope. Associated trait default functions and associated constants are deliberately not used as path resolutions in some cases to avoid incorrect replacements. Paths with type arguments are skipped in certain qualifier positions, reducing semantic precision. Candidate iteration for associated items depends on visible traits and type inference.

## Test/build signals
Compilation catches HIR API drift around scopes, path resolutions, and associated item lookup. Crate-level tests declared from `lib.rs` should exercise the path resolution, `self` restriction, and UFCS data that this module exposes to `search.rs` and `matching.rs`.
