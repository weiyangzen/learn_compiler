# Research: sources/rust-clippy/clippy_lints/src/manual_option_as_slice.rs

## Purpose
Implements `MANUAL_OPTION_AS_SLICE`, detecting match, if-let, and combinator patterns that manually turn `Option<T>` into a zero-or-one slice.

## Important APIs/Data Structures
`ManualOptionAsSlice` stores MSRV. Helpers include `check_map`, `check_as_ref`, `extract_ident_from_some_pat`, `check_some_body`, `check_arms`, `returns_empty_slice`, `is_empty_slice`, and `is_slice_from_ref`.

## Control Flow
`check_expr` skips expansions and matches several forms: two-arm matches, if-let with `Some`, `map(...).unwrap_or*`, and `map_or*` combinations with `slice::from_ref` and empty slices. All paths converge on `check_as_ref`, which requires an `as_ref` call on an `Option` and MSRV support for `Option::as_slice`, including const-context gating. The suggestion is `callee.as_slice()`.

## Dependencies
Uses Option pattern helpers, HIR method/match/if expressions, diagnostic items for `Option`, `slice::from_ref`, and `Default::default`, range-literal detection, and MSRV.

## Integration Points
Standalone late lint over expressions. It integrates with const-context method availability and common Option combinator idioms.

## Risks
The detection is intentionally syntactic and may miss semantically equivalent code. Empty-slice recognition handles common array/index/default forms but not arbitrary constants.

## Test/Build Signals
Tests should cover match arm order, if-let, `map_or`, `map_or_else`, `unwrap_or`, `unwrap_or_else`, `unwrap_or_default`, const contexts, and non-Option suppression.
