# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/algo.rs

## Purpose
This file collects small algorithms for navigating and querying syntax trees.

## Important APIs/Data Structures
Key APIs include `ancestors_at_offset`, `find_node_at_offset`, `find_node_at_range`, `skip_trivia_token`, `skip_whitespace_token`, `non_trivia_sibling`, `least_common_ancestor`, `least_common_ancestor_element`, `neighbor`, `has_errors`, `previous_non_trivia_token`, and `next_non_trivia_token`.

These APIs operate on `SyntaxNode`, `SyntaxToken`, `SyntaxElement`, `TextRange`, `TextSize`, `Direction`, and typed AST wrappers through `AstNode`.

## Control Flow
Offset lookup starts from `token_at_offset`, maps edge tokens to ancestor iterators, and merges ancestors by text-range length so smaller nodes are preferred at boundaries. Range lookup uses `covering_element(range).ancestors()`. Trivia skipping and non-trivia sibling helpers walk tokens or sibling streams in a requested `Direction`. Least-common-ancestor functions compare ancestor depths and then zip aligned ancestor chains.

## Dependencies
The file depends on `itertools::Itertools` for `kmerge_by` and on syntax crate types, including `syntax_editor::Element` for element-level LCA.

## Integration Points
These helpers are used by higher-level AST editing, assists, diagnostics, and syntax navigation code that needs common tree relationships without reimplementing rowan traversal logic.

## Risks
`has_errors` only checks direct children for `SyntaxKind::ERROR`, not the full subtree. Boundary behavior in `ancestors_at_offset` intentionally prefers smaller nodes, which may surprise callers expecting enclosing constructs. LCA functions rely on ancestor ordering and equality semantics from the underlying syntax tree.

## Test/Build Signals
There are no local tests in this file. Signals come from downstream navigation, assist, and editing tests that rely on these helpers, plus basic crate compilation.
