# Research: sources/rust/src/tools/rust-analyzer/crates/tt/src/buffer.rs

## Purpose
This file implements `Cursor`, a stateful flat-buffer cursor over `TokenTreesView`. It lets parser-style consumers walk the flattened token-tree representation while respecting subtree boundaries.

## Important APIs/Data Structures
`Cursor<'a>` stores a `TokenTreesView<'a>`, a flat `index`, and a `subtrees_stack` of open subtree indices. Public methods include `new`, `eof`, `is_root`, `end`, `token_tree`, `bump`, `bump_or_end`, `peek_two_leaves`, and `crossed`. Private helpers `at` and `last_subtree` decode flat storage entries into public `TokenTree` values.

## Control Flow
The cursor indexes directly into the flat token buffer. `bump` advances one flat token and pushes the index when entering a subtree. `token_tree` returns `None` when the current index is exactly the end of the innermost subtree. `end` asserts that the cursor is positioned at the end of the last opened subtree and pops it. `bump_or_end` either exits a finished subtree or advances into the next token. `crossed` returns the root-level prefix that has already been traversed.

## Dependencies
The file depends on crate-local `Leaf`, `Subtree`, `TokenTree`, `TokenTreesView`, and the `dispatch_ref!` macro to read any of the supported span-storage representations.

## Integration Points
`TokenTreesView::cursor` constructs this cursor for parsers that need explicit enter/end behavior instead of iterator-style subtree skipping. It integrates with the flat preorder representation from `storage.rs` and public token APIs from `lib.rs`.

## Risks
The cursor relies on `Subtree.len` being accurate and on flat storage staying in preorder. Misbalanced trees cause assertions in `end` and `bump`. `peek_two_leaves` deliberately refuses to cross the current subtree boundary, so callers must understand that it may return `None` even when flat storage has more leaves outside the subtree.

## Test/Build Signals
Signals should include parser tests using `TokenTreesView::cursor`, coverage for nested subtree enter/end behavior, `bump_or_end` at boundaries, and `peek_two_leaves` near subtree ends. Compilation verifies representation dispatch but does not by itself prove cursor invariants.
