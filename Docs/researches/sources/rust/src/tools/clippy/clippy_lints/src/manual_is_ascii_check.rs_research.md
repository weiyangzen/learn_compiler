# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_is_ascii_check.rs

## Purpose
Replaces manual ASCII range checks with dedicated methods such as `is_ascii_lowercase`, `is_ascii_uppercase`, `is_ascii_digit`, `is_ascii_alphabetic`, and `is_ascii_hexdigit`.

## Important APIs/Data Structures
`MANUAL_IS_ASCII_CHECK` is implemented by `ManualIsAsciiCheck { msrv }`. `CharRange` encodes recognized ranges and range combinations. Helpers include `check_pat`, `check_expr_range`, `check_range`, `check_lit_range`, `get_ty_sugg`, and `check_is_ascii`.

## Control Flow
`check_expr` handles `matches!(arg, range)` and closed range `.contains(&arg)` patterns. It applies MSRV checks, including const-context support. The pattern or expression range is classified into `CharRange`, then mapped to an ASCII method. If the checked value is an inferred function parameter, the lint also suggests a type annotation.

## Dependencies
Uses Clippy macro utilities to identify `matches!`, HIR range parsing, `Sugg` for receiver rendering, const-context helpers, MSRV data, and Rust literal/pattern types for char and byte ranges.

## Integration Points
The lint integrates with Clippy's late expression pass and `higher::Range` abstraction. It is sensitive to macro-root spans so it can replace an entire `matches!` macro invocation.

## Risks
It only recognizes exact canonical ranges and exact OR combinations. It avoids generic range `.contains` arguments with parameter types to prevent invalid method calls. Type annotation suggestions are coupled to inferred parameter spans.

## Test/Build Signals
Tests should include char and byte ranges, OR-pattern alphabetic and hex forms, `.contains`, const contexts, inferred parameter annotations, unsupported MSRV, generic type non-lints, and non-canonical subsets.
