# Research: sources/rust-clippy/clippy_lints/src/manual_pop_if.rs

## Purpose
Implements `MANUAL_POP_IF`, detecting manual conditional pop patterns for `Vec`, `VecDeque`, and feature-gated `BinaryHeap`.

## Important APIs/Data Structures
`ManualPopIf` stores MSRV and whether `binary_heap_pop_if` is enabled. `ManualPopIfKind` maps collection kind to peek, pop, and pop-if method names. `ManualPopIfPattern` records the collection, predicate, parameter name, diagnostic spans, and whether an automatic suggestion is safe.

## Control Flow
`check_expr` only handles `if` without `else`, then tries four pattern recognizers for each collection kind: `.is_some_and`, nested `if let`, let-chain, and `.map(...).unwrap_or(false)`. Each recognizer verifies the peeked collection matches the popped collection and extracts the predicate. `check_pop_unwrap` finds `pop().unwrap/expect/unwrap_unchecked`, including simple unsafe blocks, and decides whether the entire if can be replaced. The diagnostic suggests `collection.pop_if_method(|param| predicate);`.

## Dependencies
Uses HIR if/method/closure/pattern matching, collection diagnostic items, local-usage analysis, expression equality, source snippets, MSRV constants, feature flags, and `MultiSpan`.

## Integration Points
Standalone late lint over expressions. It integrates with standard collection diagnostic names and Rust feature availability for `BinaryHeap::pop_if`.

## Risks
Automatic suggestions are disabled for `else if` or when the pop is embedded among other code. Predicate movement may be sensitive to binding/reference semantics and must remain conservative.

## Test/Build Signals
Tests should cover all four syntactic patterns, all collection kinds, `unwrap` variants, unsafe `unwrap_unchecked`, non-suggestable contexts, MSRV/feature gates, and mismatched collections.
