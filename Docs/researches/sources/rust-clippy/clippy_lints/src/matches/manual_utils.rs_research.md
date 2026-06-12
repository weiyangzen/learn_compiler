# Research: sources/rust-clippy/clippy_lints/src/matches/manual_utils.rs

## Purpose
Provides shared recognition and suggestion-building logic for manual `Option` combinator lints such as manual map/filter-style conversions. It abstracts common `Some`/`None` pattern parsing, binding analysis, and closure/function suggestion decisions.

## Important APIs/Data Structures
The central API is `check_with`, which accepts a caller-provided mapping function to build lint-specific suggestion metadata. `SuggInfo`, `OptionPat`, and `SomeExpr` carry suggestion text, option pattern state, and matched body information. Helpers include `try_parse_pattern`, `can_pass_as_func`, and `is_none_arm_body`.

## Control Flow
`check_with` validates a two-branch match-like shape, identifies the `Some` arm and `None` arm, checks reference binding modes and capture constraints, then extracts the expression that should become a combinator body. It optionally reduces closures to function paths when the bound local is passed directly.

## Dependencies
Uses `clippy_utils` for diagnostics, HIR/source snippets, pattern helpers, capture analysis, expression peeling, and option recognition. It depends on rustc HIR binding modes, mutability, paths, and type checking.

## Integration Points
Used by several files in `matches/` that implement manual `Option` combinator lints. It is not a lint declaration by itself; it is a utility layer for lint modules dispatched from `matches/mod.rs`.

## Risks
Incorrect capture or reference handling can change moves, borrows, or closure signatures. The code is intentionally conservative around by-reference bindings, mutable captures, guards, and comments.

## Test/Build Signals
Tests should exercise `Some` first/second ordering, wildcard `None`, `ref` and `ref mut`, direct function suggestions, closures, captured locals, and comments. Build risk tracks rustc changes to HIR binding modes and capture metadata.
