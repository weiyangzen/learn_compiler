# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/utils.rs

## Purpose
Provides a shared layout-compatibility predicate for transmute lints that compare component types.

## Important APIs/Data Structures
The only API is `is_layout_incompatible(cx, from, to) -> bool`. It normalizes both types and compares `layout.size` plus ABI alignment.

## Control Flow
The helper obtains the current typing environment, normalizes both input types with erased regions, computes layouts for both normalized types, and returns `true` only when size or ABI alignment differs. Any failure returns `false`.

## Dependencies
Uses rustc type normalization, `layout_of`, `Unnormalized::new_wip`, and `LateContext::typing_env`.

## Integration Points
Used by collection transmute checks to decide whether generic arguments are safe to reinterpret.

## Risks
Failure-to-compute means no lint, which avoids false positives but can miss unsound cases involving opaque, generic, or otherwise unresolved layouts.

## Test/Build Signals
Tests should validate incompatible size, incompatible alignment, compatible newtypes, normalized aliases, and unresolved generic cases that should not lint.
