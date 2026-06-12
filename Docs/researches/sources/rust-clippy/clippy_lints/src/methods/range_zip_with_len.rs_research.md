# Research: sources/rust-clippy/clippy_lints/src/methods/range_zip_with_len.rs

## Purpose
Detects iterator patterns like `items.iter().zip(0..items.len())` and suggests `enumerate()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers `for_loop_pattern` and `methods_pattern` locate tuple patterns that consume the zipped iterator so suggestions can swap bindings when needed.

## Control Flow
The check verifies that `.zip()` is an iterator method, the zipped argument is a `0..x.len()` range, and the iterator receiver path matches the `len` receiver path. It then emits a multipart suggestion replacing the chain with `.iter().enumerate()` and optionally swapping tuple pattern bindings.

## Dependencies
Uses `higher::Range`, integer constant detection, `SpanlessEq`, HIR parent navigation, snippets, and diagnostic multipart suggestions.

## Integration Points
Emits `RANGE_ZIP_WITH_LEN`. The parent methods pass provides the `.zip()` expression, receiver, and zip argument.

## Risks
Pattern-aware rewrites can be wrong when the consumer shape is not a simple two-element tuple. The code downgrades applicability and adds notes when it cannot safely invert bindings.

## Test/Build Signals
Tests should include method chains, `for` loops, tuple binding swaps, non-matching paths, nonzero ranges, and cases where the iterator order cannot be rewritten safely.
