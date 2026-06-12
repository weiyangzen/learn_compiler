# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/extend_selection.rs

## Purpose
This module implements expand/shrink selection behavior by growing a current file range to the next useful syntactic construct.

## Important APIs/Data Structures
- `extend_selection(db, frange)` returns the next `TextRange`.
- `try_extend_selection` contains the selection-growth policy.
- Helpers include `extend_tokens_from_range` for macro token trees, `shallowest_node`, `extend_single_word_in_comment_or_string`, `extend_ws`, `pick_best`, `extend_list_item`, and comment-adjacency helpers.

## Control Flow
For an empty selection, the code selects whitespace line spans, single words in comments/strings, or the best token at the offset. For a non-empty selection, it selects the containing token or node, handles comments and macro token trees specially, moves to the shallowest same-range node, extends list items to include delimiters/whitespace, and otherwise returns the parent range.

## Dependencies
It depends on HIR `Semantics` for macro descent, `ide_db::RootDatabase`, syntax token/node navigation, AST comment/string support, `algo::least_common_ancestor`, trivia skipping, and `crate::FileRange`.

## Integration Points
This is the implementation for editor expand/shrink selection actions and is called through `Analysis`. Macro-aware selection integrates with semantic expansion mapping so user-visible token ranges grow coherently from macro contents back to the call site.

## Risks
Selection quality depends on many syntax-kind lists and heuristics. Macro token mapping can fail or produce unintuitive ranges when expansions are recursive or do not map cleanly. Unicode string/comment word selection must respect UTF-8 boundaries.

## Test/Build Signals
The tests cover arithmetic, function parameters, arrays, tuples, where clauses, comments/doc comments, strings, lifetimes, whitespace at line starts, trait-bound delimiter handling, tuple types/values/patterns, macro and recursive macro selections, and wide Unicode characters. Focused signal: `cargo test -p ide extend_selection`.
