# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_flatten.rs

## Purpose
Detects `map(...).flatten()` and suggests `filter_map`, `flat_map`, or `and_then` depending on receiver and mapped return type.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, map_arg, map_span)`. `try_get_caller_ty_name_and_method_name` chooses the replacement method, and `is_map_to_option` inspects the map callable return type.

## Control Flow
For iterator flattening, the lint uses `filter_map` if the map callable returns `Option`, otherwise `flat_map`. For `Option` or `Result` receivers, it suggests `and_then`. It then builds a replacement over the `map` through `flatten` span. If comments exist in that span, applicability is downgraded.

## Dependencies
Uses Clippy diagnostics, snippets, comment detection, HIR expressions, type-based method resolution, closure/function signature inspection, diagnostic type names, and symbols.

## Integration Points
Called from method-chain recognition for `flatten` after `map`. Emits `MAP_FLATTEN`.

## Risks
Callable return type inference is central for choosing `filter_map` versus `flat_map`. Comment-containing spans are not automatically rewritten to avoid deleting user comments.

## Test/Build Signals
Tests should include iterator-to-option, iterator-to-iterator, `Option`, `Result`, function pointers, closures, comments between methods, and nonmatching receiver types.
