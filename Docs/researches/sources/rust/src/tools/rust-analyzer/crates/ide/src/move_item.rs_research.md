# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/move_item.rs

## Purpose

`move_item.rs` implements the editor command that moves the syntactic item under the cursor or selection up or down. It supports both top-level items and many list-like constructs such as arguments, generic parameters, variants, and bounds.

## Important APIs/data structures

- `Direction::{Up, Down}` selects movement direction.
- `move_item(db, FileRange, Direction) -> Option<TextEdit>` is the production entry point.
- `find_ancestors` finds the nearest movable syntax node from a selected element.
- `move_in_direction` dispatches between list-element swapping and sibling-node replacement.
- `swap_sibling_in_list` handles AST lists where commas and separators must be preserved.
- `replace_nodes` builds the final `TextEdit`, preserving `$0` cursor snippets for empty cursor moves.
- `TextEditBuilder` and `ide_db::syntax_helpers::tree_diff::diff` produce edits that retain surrounding trivia better than raw text replacement.

## Control flow

`move_item` parses the file with semantics, chooses either the best identifier-like token at an empty cursor or the syntax element covering a non-empty range, and delegates to `find_ancestors`. `find_ancestors` walks from the token parent through ancestors until it finds a syntax kind in the hard-coded movable set.

`move_in_direction` treats known list nodes specially by swapping adjacent semantic children in the requested direction. For other movable nodes, it swaps with the previous or next syntax sibling. `replace_nodes` computes whether the cursor lies in either swapped node, inserts a `$0` snippet marker into the moved text when possible, applies a tree diff from the first node to the second, and replaces the second node with the first node text.

## Dependencies

- `hir::Semantics` parses files in the database.
- `ide_db::{FileRange, RootDatabase}` supplies analysis inputs.
- `ide_db::text_edit` and `tree_diff::diff` produce structured edits.
- `syntax` supplies AST nodes, syntax kinds, text ranges, and `match_ast!`.
- `itertools::tuple_windows` finds adjacent list items.

## Integration points

The IDE analysis API exposes this to editor commands "Move item up" and "Move item down." It returns a `TextEdit` only; callers apply it to the file and interpret `$0` as a snippet cursor marker where supported. The movable syntax-kind list encodes the feature's supported Rust constructs.

## Risks

- The movable syntax-kind list must be kept current as syntax kinds and desired editor behavior evolve.
- Sibling swaps operate on syntax siblings, so comments, attributes, whitespace, and incomplete code can affect the moved range.
- The `$0` marker relies on snippet-aware clients; a FIXME notes limitations for non-empty selections.
- List fallback recurses to parent movement when the cursor is outside list items, which may move a larger enclosing construct than expected.

## Test/build signals

The extensive in-file tests cover match arms, statements, expressions, top-level items, impls, use items, params, args, generic params and args, enum variants, type bounds, trait item prioritization, weird nesting, cursor-at-start/end behavior, no-op boundaries, and empty files. The most relevant validation is the `move_item` test module in the `ide` crate.
