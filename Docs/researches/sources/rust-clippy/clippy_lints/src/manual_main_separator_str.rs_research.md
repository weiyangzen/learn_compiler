# Research: sources/rust-clippy/clippy_lints/src/manual_main_separator_str.rs

## Purpose
Implements `MANUAL_MAIN_SEPARATOR_STR`, replacing `&std::path::MAIN_SEPARATOR.to_string()` with `std::path::MAIN_SEPARATOR_STR`.

## Important APIs/Data Structures
`ManualMainSeparatorStr` stores MSRV and uses no custom data structures beyond HIR expression matching.

## Control Flow
`check_expr` peels references from the expression, finds zero-argument `to_string` calls on the diagnostic const `path_main_separator`, confirms the method comes from `ToString`, checks the adjusted expression type is `&str`, and gates on `PATH_MAIN_SEPARATOR_STR`. It emits a machine-applicable replacement.

## Dependencies
Uses HIR method/path matching, diagnostic items for `ToString` and `MAIN_SEPARATOR`, type checking for immutable `&str`, reference peeling, and MSRV.

## Integration Points
Standalone late lint over expressions. It integrates with Rust path diagnostic metadata to avoid matching unrelated constants named similarly.

## Risks
Only the direct conversion/reference shape is handled. More complex temporary bindings or formatting paths are not linted.

## Test/Build Signals
Tests should cover direct references, extra references, wrong receiver consts, non-`&str` adjusted types, MSRV gating, and trait method disambiguation.
