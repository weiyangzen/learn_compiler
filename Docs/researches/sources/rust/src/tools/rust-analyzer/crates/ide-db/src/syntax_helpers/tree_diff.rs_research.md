# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/syntax_helpers/tree_diff.rs

## Purpose

`tree_diff.rs` computes a syntax-tree diff that can be converted into a `TextEdit`. It is used when assists or syntax editors construct a new tree and need a concrete text edit that transforms the old source into the new source.

## Important APIs and Data Structures

`TreeDiffInsertPos` identifies insertion anchors as either after an existing syntax element or as the first child of an element. `TreeDiff` stores replacements in an `FxHashMap<SyntaxElement, SyntaxElement>`, deletions as ordered `SyntaxElement`s, and insertions in an order-preserving `FxIndexMap<TreeDiffInsertPos, Vec<SyntaxElement>>`. `TreeDiff::into_text_edit` emits insert, replace, and delete operations into a `TextEditBuilder`; `is_empty` checks whether the diff has no changes. `diff(from, to)` is the public diff constructor.

## Control Flow

`diff` first compares roots with `syntax_element_eq`, which checks kind, text length, and textual equality for nodes or tokens. If roots differ, recursive `go` compares matching node children. Token-vs-node or incompatible elements become replacements. Missing RHS children become deletions, missing LHS children become insertions after the last matched element or as first child. For differing children, the algorithm looks ahead in RHS for the current LHS element; if found, all skipped RHS elements become insertions, otherwise it recurses into the pair.

`into_text_edit` applies insertions first, then replacements, then deletions. Insertions use anchor offsets and stringify syntax elements, replacements use source text ranges, and deletions delete original ranges.

## Dependencies

The module depends on `syntax::{SyntaxNode, SyntaxElement, NodeOrToken}`, local `text_edit::TextEditBuilder`, local `FxIndexMap`, `rustc_hash::FxHashMap`, and `tracing`/`cov_mark` instrumentation.

## Integration Points

`SourceChangeBuilder` uses this diff when committing syntax-editor edits or mutable tree changes. Many assists rely on it indirectly to turn AST-level transformations into client-applicable text edits while preserving surrounding text where possible.

## Risks

The algorithm is explicitly described as inefficient and heuristic. It can produce non-minimal diffs, especially around reordered or similar syntax, though tests ensure the resulting edit reproduces the target text. Insertions at the same offset are order-sensitive. Replacements keyed in a hash map may not have deterministic iteration order, so consumers should avoid depending on edit ordering except through `TextEditBuilder` correctness. Large trees or many ambiguous children can make lookahead expensive.

## Test and Build Signals

Local tests cover replacing node/token roots, parent replacement, insertions at end/middle/start/first child, deletions at end/middle/start, use-tree merging, and a larger early-return assist transformation. Each test verifies both the debug diff shape and that applying the generated `TextEdit` converts `from` exactly into `to`.
