# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_option_as_slice.rs

## Purpose
Finds manual conversions from `Option<T>` or `Option<&T>` to a slice and suggests `Option::as_slice()`.

## Important APIs/Data Structures
`MANUAL_OPTION_AS_SLICE` is implemented by `ManualOptionAsSlice { msrv }`. Helpers include `check_map`, `check_as_ref`, `extract_ident_from_some_pat`, `check_some_body`, `check_arms`, `returns_empty_slice`, `is_empty_slice`, and `is_slice_from_ref`.

## Control Flow
`check_expr` recognizes several forms: two-arm matches, `if let Some(x)`, `map(...).unwrap_or*`, and `map_or*`. The Some branch must call `std::slice::from_ref` on the bound value, and the None/default branch must yield an empty slice. `check_as_ref` confirms the receiver is `Option` followed by `.as_ref()` and then emits `option.as_slice()`.

## Dependencies
Uses Clippy helpers for `Some` and `None` patterns, HIR method matching, `MaybeResPath`, `MaybeQPath`, range literal detection, source snippets, const-context MSRV checks, and diagnostic items for `slice::from_ref` and `Default::default`.

## Integration Points
This standalone expression lint coordinates with stabilization gates for normal and const `Option::as_slice`.

## Risks
The lint currently requires `.as_ref()` before conversion, so by-value forms outside that shape are ignored. Empty slice detection is broad but conservative around indexing and defaults.

## Test/Build Signals
Tests should cover match, if-let, map/unwrap variants, `map_or` and `map_or_else`, empty slice spellings, const contexts, non-Option receivers, and MSRV boundaries.
