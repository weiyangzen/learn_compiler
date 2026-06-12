# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_strip.rs

## Purpose
Detects `starts_with`/`ends_with` checks followed by slicing with the tested pattern length, and suggests `strip_prefix` or `strip_suffix`.

## Important APIs/Data Structures
`MANUAL_STRIP` is implemented by `ManualStrip { msrv }`. `StripKind` identifies prefix versus suffix. Helpers include `len_arg`, `constant_length`, `eq_pattern_length`, `is_ref_str`, `peel_ref`, and `find_stripping`, whose visitor records stripping expressions and binding counts.

## Control Flow
`check_expr` parses `if` expressions whose condition is a `str_starts_with` or `str_ends_with` method call. It rejects mutable use of the target inside the then body. The visitor searches the body for `target[pattern.len()..]` or `target[..target.len() - pattern.len()]`, including constant string/char lengths. If found and MSRV supports strip methods, it rewrites the condition to `if let Some(name) = target.strip_prefix(pattern)` or suffix equivalent, optionally reusing a simple `let` binding name.

## Dependencies
Uses HIR visitors, mutation analysis, constant evaluation, diagnostic item names for string methods, source snippets, MSRV data, and binding counting via `FxHashMap`.

## Integration Points
This late expression lint connects string method diagnostics with slice-index analysis. It emits multipart suggestions touching the condition, optional local `let`, and each stripping expression.

## Risks
The replacement introduces a new binding, so name reuse and shadowing are carefully limited. Comments, complex bindings, target mutation, and non-local targets reduce applicability or suppress the lint.

## Test/Build Signals
Tests should cover prefix and suffix slicing, literal and `.len()` lengths, reused let bindings, multiple uses, target mutation, constants, char patterns, MSRV boundaries, and invalid slicing shapes.
