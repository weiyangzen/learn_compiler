# Research: sources/rust/src/tools/clippy/clippy_lints/src/useless_conversion.rs

## Purpose
This file implements `USELESS_CONVERSION`, a complexity lint for redundant `Into`, `TryInto`, `From`, `TryFrom`, and `IntoIterator` conversions that preserve the same type.

## Important APIs/Data Structures
- `UselessConversion` tracks try-desugar arms and macro expansion depth.
- `MethodOrFunction` maps argument positions to function parameter positions.
- `into_iter_bound`, `into_iter_call`, and `into_iter_deep_call` analyze `.into_iter()` in function arguments and chains.
- `has_eligible_receiver` and `adjustments` refine map/from and receiver suggestions.

## Control Flow
`check_expr` skips non-desugaring macro expansions and try-desugar arms. It handles `map(Into::into)`/`map(From::from)`-style conversions, direct `.into()`, `.try_into()`, `From::from`, `TryFrom::try_from`, and `.into_iter()`. The `.into_iter()` branch first checks whether a parent function parameter accepts `IntoIterator` and all other bounds still hold for the receiver; otherwise it falls back to same-type iterator checks with exclusions for copy receivers, mutability-sensitive locals, certain `FnMut` receiver methods, and range migration cases.

## Dependencies
The lint uses Clippy diagnostics, resource/path helpers, snippets, suggestion helpers, type comparison, copy checks, parent expression lookup, rustc trait obligations/inference, type adjustments, lang items, and diagnostic symbols.

## Integration Points
It is deeply integrated with rustc type checking and trait selection to verify whether removing `.into_iter()` preserves bounds. It also coordinates with try desugaring and macro expansion state to avoid duplicated or misleading diagnostics.

## Risks
This lint has many semantic edge cases: auto-borrow/deref adjustments, iterator ownership, copy semantics, function bounds, range migration, and macro expansion depth. Conservative early returns reduce false positives but can create false negatives.

## Test/Build Signals
Tests should cover each conversion family, same/different types, type aliases, try desugaring, `IntoIterator` parameter bounds with extra constraints, chained `.into_iter()`, arrays/ranges, copy and non-mutable locals, iterator methods requiring `FnMut`, and macros. Build failures may follow rustc inference, obligation, or adjustment API changes.
