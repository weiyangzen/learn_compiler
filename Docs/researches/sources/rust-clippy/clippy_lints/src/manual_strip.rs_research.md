# Research: sources/rust-clippy/clippy_lints/src/manual_strip.rs

## Purpose
Implements `MANUAL_STRIP`, suggesting `strip_prefix` or `strip_suffix` when code tests `starts_with`/`ends_with` and manually slices by pattern length.

## Important APIs/Data Structures
`ManualStrip` stores MSRV. `StripKind` distinguishes prefix and suffix. Helpers include `len_arg`, `constant_length`, `eq_pattern_length`, `is_ref_str`, `peel_ref`, and `find_stripping`, which uses an inner visitor to collect slicing expressions and binding counts.

## Control Flow
`check_expr` matches `if target.starts_with(pattern)` or `ends_with`. It rejects unresolved targets and local targets mutated in the then branch. `find_stripping` walks the then body for string slices matching either `[pattern.len()..]` or `[..target.len() - pattern.len()]`, including constant string/char lengths. If found and MSRV permits, it suggests rewriting the condition to `if let Some(name) = target.strip_prefix/suffix(pattern)` and replacing repeated slices with the bound name, optionally removing an initial `let` binding.

## Dependencies
Uses HIR visitors, mutation analysis, constant evaluation, expression equality, `higher::Range`, diagnostic method names, snippets with applicability, and MSRV.

## Integration Points
Standalone late lint over if expressions. It integrates with string method diagnostic names and local mutation analysis.

## Risks
The rewrite can be complex, so placeholders are used unless an initial binding can be safely reused. Mutations, rebinding, and unusual slice forms are conservative failure points.

## Test/Build Signals
Tests should cover prefix/suffix, literal and `.len()` lengths, mutable target suppression, repeated strips, initial let reuse, binding conflicts, MSRV, and char pattern lengths.
