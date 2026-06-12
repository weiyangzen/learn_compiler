# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_get_then_check.rs

## Purpose
Detects map/set `get(key).is_some()` or `get(key).is_none()` checks and suggests `contains_key` or `contains`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers `is_a_std_set_type` and `is_a_std_map_type` classify standard collections.

## Control Flow
The check recognizes the collection type and option-check method. For maps it suggests `contains_key(key)`; for sets it suggests `contains(key)`. Negated forms are used for `is_none`.

## Dependencies
Uses diagnostic names for standard map/set types, snippets, HIR method calls, and diagnostics.

## Integration Points
Emits `UNNECESSARY_GET_THEN_CHECK` for candidate method chains.

## Risks
Custom collection APIs may have different `get` semantics, so type filtering to standard collections is important.

## Test/Build Signals
Tests should include `HashMap`, `BTreeMap`, `HashSet`, `BTreeSet`, `is_some`, `is_none`, custom `get`, and borrowed key expressions.
