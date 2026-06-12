# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_pop_if.rs

## Purpose
Detects manual conditional pop patterns for `Vec`, `VecDeque`, and feature-gated `BinaryHeap`, suggesting the corresponding `pop_if`, `pop_back_if`, or `pop_front_if`.

## Important APIs/Data Structures
`MANUAL_POP_IF` is implemented by `ManualPopIf { msrv, binary_heap_pop_if_feature_enabled }`. `ManualPopIfKind` maps collection kinds to peek, pop, and pop-if method names. `ManualPopIfPattern` stores the matched collection, predicate, parameter name, spans, and whether an automatic suggestion is safe.

## Control Flow
`check_expr` only handles `if COND { BODY }` without an else. For each supported collection kind, it tries patterns based on `is_some_and`, nested `if let`, let-chains, and `map(...).unwrap_or(false)`. `check_pop_unwrap` verifies the body calls `collection.pop*().unwrap/expect/unwrap_unchecked`, including simple unsafe blocks. Equivalent collection expressions are compared before a lint is emitted.

## Dependencies
Uses MSRV data, feature flags from `TyCtxt`, HIR expression visitors, `eq_expr_value`, local-use checks, diagnostic items for collection types, source snippets, and whitespace scanning to decide machine applicability.

## Integration Points
The lint is a late expression pass. It uses language feature detection for `binary_heap_pop_if`, and MSRV gates for stabilized collection methods.

## Risks
Patterns embedded in larger bodies are linted with help only, not auto-fixed. Else-if placement disables automatic suggestions. Predicate capture and formatting rely on source snippets.

## Test/Build Signals
Tests should cover all supported collections, all recognized condition shapes, `unwrap`, `expect`, `unwrap_unchecked`, non-identical collection expressions, else-if cases, comments in blocks, feature-gated BinaryHeap, and MSRV failures.
