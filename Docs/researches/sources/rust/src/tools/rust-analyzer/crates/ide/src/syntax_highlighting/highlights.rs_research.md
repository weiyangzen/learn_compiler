# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/highlights.rs

## Purpose

This file stores nested highlight ranges and flattens them into non-overlapping ranges suitable for clients.

## Important APIs/data structures

- `Highlights` owns a root `Node` and exposes `new`, `add`, `add_with`, and `to_vec`.
- `Node` stores one `HlRange` and nested child nodes.
- `add_with` applies parent-module config filtering before inserting a range.

## Control flow

`Highlights::new` creates a root node spanning the requested range with an empty highlight. `Node::add` asserts that the new range is inside the current node, uses fast paths for append/nesting, then uses `equal_range_by` to find overlapping children. If the new range is contained by a single child, insertion recurses. Otherwise, overlapping children are spliced under the new node. `flatten` emits the current node's highlight for gaps between children, recursively emits children, and returns a flat sequence.

## Dependencies

The file depends on `TextRange`, `stdx::equal_range_by`, `HighlightConfig`, `HlRange`, and `HlTag`. It calls `super::filter_by_config` rather than duplicating filtering logic.

## Integration points

The parent highlighting traversal inserts raw and injected ranges into `Highlights`; HTML and LSP consumers receive the flattened result from `to_vec`. The structure lets injected escape, format, doctest, and doc-link ranges override broader string/comment ranges without losing surrounding spans.

## Risks

`Node::add` panics if a range lies outside the root/current node, so callers must map injection ranges correctly. Overlapping behavior assumes ranges can be represented as a nesting tree after splicing; unexpected partial overlaps are reparented under the new range, making insertion order semantically important.

## Test/build signals

There are no in-file tests. Correctness is indirectly tested by parent syntax-highlighting expectations that require stable non-overlapping output.
