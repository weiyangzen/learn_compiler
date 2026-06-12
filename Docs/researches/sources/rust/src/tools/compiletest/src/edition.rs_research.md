# Research: sources/rust/src/tools/compiletest/src/edition.rs

## Purpose

`edition.rs` defines compiletest's representation of Rust editions and parses edition strings from command-line options or `//@ edition` directives.

## Important APIs and Data Structures

- `Edition` has `Year(u32)` and `Future` variants.
- Derived ordering is load-bearing: `Future` sorts after year editions.
- `Display` renders the edition as a rustc-compatible string.
- `parse_edition()` accepts `future` or a numeric year.

## Control Flow

Callers trim input and pass it to `parse_edition()`. Numeric parsing failures call `fatal!()`. `directives.rs` builds exact or ranged edition directives on top of this primitive, then inserts `--edition=...` into compile flags.

## Dependencies

The module depends on the crate-level `fatal!` macro and standard formatting.

## Integration Points

`lib.rs` uses it for the `--edition` config option. `directives.rs` uses it for `//@ edition` and range selection. `handlers.rs` prevents users from setting edition through raw compile flags.

## Risks

The enum variant order must not change without updating range comparison semantics. The parser accepts any numeric year, so policy validation for supported editions is not in this file.

## Test and Build Signals

`directives/tests.rs` checks edition ordering, exact values, range parsing, inverted ranges, future edition handling, and default-edition selection.
