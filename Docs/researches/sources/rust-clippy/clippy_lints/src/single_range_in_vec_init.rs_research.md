# Research: sources/rust-clippy/clippy_lints/src/single_range_in_vec_init.rs

## Purpose
Implements the `SINGLE_RANGE_IN_VEC_INIT` suspicious lint. It catches `[0..200]` and `vec![0..200]`, which create a single range element rather than a sequence of values or an array/vector of a given length.

## Important APIs/Data Structures
`SingleRangeInVecInit` is a late lint. `SuggestedType` distinguishes array and `Vec` syntax and formats messages/syntax delimiters. The lint uses `VecArgs` to parse `vec!` macro arguments and range-desugaring metadata to verify that the lone element is a range expression.

## Control Flow
`check_expr` first extracts a single array element or a single `vec!` macro element. It then requires the element to be a desugared `Range` struct expression with start/end fields and verifies source text starts and ends like the original construct. It emits suggestions for collecting the range into a `Vec` when the element type implements range stepping and for `[start; len]`/`vec![start; len]` when the start type is `Copy` and the end is a usable `usize`-style literal.

## Dependencies
The lint depends on Clippy macro helpers, `VecArgs`, source snippets with context, trait implementation checks, `is_no_std_crate`, rustc range desugaring spans, and literal suffix inspection.

## Integration Points
It integrates with no-std awareness: the full-range collection suggestion is skipped for no-std crates because it names `std::vec::Vec`. It also integrates with trait queries for `Step` and `Copy` to avoid impossible suggestions.

## Risks
Suggestions are `MaybeIncorrect` because user intent is ambiguous: they may have meant a collection of range values. Source-text guards are needed because macro and desugaring spans can be misleading.

## Test/Build Signals
No inline tests are present. UI coverage should include array and `vec!` forms, no-std behavior, non-step types, non-copy starts, suffixed end literals, and macro-origin source spans.
