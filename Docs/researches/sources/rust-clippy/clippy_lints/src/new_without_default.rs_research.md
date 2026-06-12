# Research: sources/rust-clippy/clippy_lints/src/new_without_default.rs

## Purpose
Warns when an exported type has an exported inherent `pub fn new() -> Self` with no arguments but lacks a `Default` implementation.

## Important APIs/Data Structures
`NewWithoutDefault` caches a `HirIdSet` of local ADTs implementing `Default`. `create_new_without_default_suggest_msg` builds an `impl Default` snippet that delegates to `Self::new()`.

## Control Flow
`check_item` processes inherent impl blocks, finds associated functions named `new`, and filters out unsafe, doc-hidden, generic, parameterized, non-exported, macro-generated, or non-`Self`-returning functions. It lazily gathers existing `Default` impls, skips already-covered types, merges relevant generics/where clauses and cfg attributes, then suggests prepending a new impl block.

## Dependencies
Uses HIR impl items, associated item metadata, effective visibility, return type helpers, source reindentation, parsed cfg-trace attributes, and diagnostic item `Default`.

## Integration Points
Works at the impl-item level but suggests an item-level insertion before the inherent impl.

## Risks
Suggestion applicability degrades when attributes cannot safely be inherited. Generic and where-clause formatting is fragile and must preserve user syntax.

## Test/Build Signals
Tests should cover generics, where clauses, existing `Default`, doc-hidden/unsafe/private `new`, cfg attributes, macro expansions, and rustfix formatting.
