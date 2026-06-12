# Research: sources/rust/src/tools/clippy/clippy_utils/src/sym.rs

## Purpose
This file defines Clippy's extra interned symbols and re-exports rustc's predefined `sym` constants. These symbols allow Clippy code to compare names using `Symbol` constants instead of repeatedly interning strings.

## Important APIs/Data Structures
- `pub use rustc_span::sym::*` imports all rustc predefined symbols into Clippy's `sym` module.
- `EXTRA_SYMBOLS` is the string slice supplied to `rustc_interface::Config` so the compiler session preloads Clippy-specific symbols.
- `generate!` creates one `pub const` `rustc_span::Symbol` per listed symbol, offset by `PREDEFINED_SYMBOLS_COUNT`.
- `val!` supports default `stringify!(name)` content or explicit string literals for symbols whose Rust identifier differs from textual content.

## Control Flow
The file is primarily macro expansion. `generate!` emits `EXTRA_SYMBOLS` in the same order as the generated constants. Each generated constant's numeric value is `PREDEFINED_SYMBOLS_COUNT + index`, so the order of `EXTRA_SYMBOLS` and constants must remain identical.

## Dependencies
It depends on `rustc_span::symbol::PREDEFINED_SYMBOLS_COUNT`, `rustc_span::Symbol`, and the compiler configuration path that consumes `EXTRA_SYMBOLS`. The listed symbols are used throughout Clippy utilities and lints, including files in this work item such as `paths.rs`, `usage.rs`, `ty/mod.rs`, and `qualify_min_const_fn.rs`.

## Integration Points
Other modules import `crate::sym` to compare diagnostic names, path segments, method names, macro names, crate names, and lint names. `paths.rs` builds `PathLookup` constants from these symbols. The rustc interface setup must register `EXTRA_SYMBOLS` before constants are interpreted meaningfully.

## Risks
The generated symbol constants are positional. Any mismatch between `EXTRA_SYMBOLS` registration order and constant indexes would corrupt symbol comparisons. The comment states `cargo dev fmt` keeps the macro list sorted, so manual edits can violate repository conventions. Explicit string values such as newline, quotes, or `Cargo.toml` must be represented carefully.

## Test/Build Signals
There are no local tests. Build and runtime correctness depend on Clippy startup registering `EXTRA_SYMBOLS`. Failures usually surface as broken name/path matching in many lints rather than in this file directly.
