# Research: sources/rust/src/tools/clippy/clippy_lints/src/unsafe_removed_from_name.rs

## Purpose
This early lint detects imports that alias an item containing `unsafe` or `Unsafe` to a name that omits that marker, reducing API clarity.

## Important APIs/Data Structures
The pass is `UnsafeNameRemoval`. Helpers are `check_use_tree`, `unsafe_to_safe_check`, and `contains_unsafe`.

## Control Flow
`check_item` walks use trees recursively. For simple aliased imports, it ignores `_` aliases, extracts the original last path segment, and lints if the old name contains unsafe text while the alias does not.

## Dependencies
It depends on rustc AST use trees, early lint context, identifiers, spans, and basic diagnostics.

## Integration Points
As an `EarlyLintPass`, it operates before name resolution and bases decisions on import syntax only.

## Risks
The match is string-based and case-limited to `unsafe` and `Unsafe`; it does not understand semantic unsafety. It can miss unusual casing and can flag names where the substring is coincidental.

## Test/Build Signals
Tests should cover simple aliases, nested use trees, glob imports skipped, `_` aliases skipped, lowercase and CamelCase unsafe names, and aliases retaining unsafe. Build risk is low.
