# Research: sources/rust-clippy/clippy_utils/src/sym.rs

## Purpose
This file defines Clippy-specific interned symbols and re-exports rustc's predefined `sym` symbols. It gives Clippy lints stable `sym::name` constants for diagnostic names, method names, path segments, lint names, and configuration identifiers.

## Important APIs/data structures
`EXTRA_SYMBOLS` is the string table supplied to `rustc_interface::Config`. The `generate!` macro creates one `rustc_span::Symbol` constant per listed name, offset by `PREDEFINED_SYMBOLS_COUNT`. The helper macro `val!` maps identifiers to either their identifier spelling or an explicit literal value.

## Control flow
At compile time, `generate!` expands the sorted symbol list into the string slice and matching constants. Symbols with explicit literal values, such as newline markers or dashed command names, use that literal in `EXTRA_SYMBOLS`; others use `stringify!`.

## Dependencies
The module depends on `rustc_span::symbol::PREDEFINED_SYMBOLS_COUNT`, `rustc_span::Symbol`, and `rustc_span::sym::*`. It uses macro metavariable indexing to assign stable offsets within the Clippy extra symbol table.

## Integration points
Other Clippy utility modules import `crate::sym` for diagnostic item names, method names, known type names, macro names, and lint identifiers. `paths.rs`, `ty/mod.rs`, `usage.rs`, and many lints depend on these symbols to avoid repeated string interning.

## Risks
The list must remain sorted according to the repository's formatting tooling, and the generated constants must align with the `EXTRA_SYMBOLS` table supplied to rustc. Renaming or removing a symbol can break path matching, diagnostic-item checks, or lint logic at compile time.

## Test/build signals
There are no unit tests. Build success verifies that all referenced symbols exist, and the comment states `cargo dev fmt` maintains ordering of the `generate!` invocation.
