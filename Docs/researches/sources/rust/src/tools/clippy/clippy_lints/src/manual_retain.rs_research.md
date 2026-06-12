# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_retain.rs

## Purpose
Detects assignments that rebuild a collection through filtering and collecting, then suggests in-place `.retain()`.

## Important APIs/Data Structures
`MANUAL_RETAIN` is implemented by `ManualRetain { msrv }`. Key helpers are `check_into_iter`, `check_iter`, `check_to_owned`, `make_sugg`, `match_acceptable_sym`, `match_acceptable_type`, `match_map_type`, and `make_span_lint_and_sugg`. `ACCEPTABLE_METHODS` lists iterator diagnostic items accepted for `.iter()` forms.

## Control Flow
`check_expr` looks for `left = target.collect()`. It then tries three shapes: `left.into_iter().filter(...).collect()`, `left.iter().filter(...).copied/cloned().collect()`, and `String::chars().filter(...).collect-to-owned`. The left-hand expression must equal the collection feeding the iterator. Map types receive special closure parameter rewrites to match `retain`'s key/value callback signature.

## Dependencies
Uses diagnostic item resolution for iterator methods, `SpanlessEq`, source snippets, MSRV checks for collection-specific retain methods, and Rust HIR closure/pattern inspection.

## Integration Points
The lint is a late expression pass and depends on diagnostic names for standard collections and iterator adapters. It bridges collection-specific APIs for Vec, VecDeque, sets, maps, BinaryHeap, and String.

## Risks
The lint avoids several binding cases where stripping references would be complex. Suggestions are machine-applicable only for recognized closure parameter patterns; missed opportunities are expected.

## Test/Build Signals
Tests should include `into_iter`, `iter().filter().copied`, `cloned`, maps with tuple closures, strings with `chars`, unsupported collection types, MSRV-gated collections, and cases where left and source are not expression-equal.
