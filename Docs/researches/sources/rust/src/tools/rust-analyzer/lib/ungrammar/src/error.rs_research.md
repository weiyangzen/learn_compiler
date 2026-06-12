# Research: sources/rust/src/tools/rust-analyzer/lib/ungrammar/src/error.rs

## Purpose
Defines the error type, result alias, formatting, and internal helper macros for ungrammar lexing/parsing failures.

## Important APIs/data structures
`Result<T, E = Error>` is the crate result alias. `Error` stores a message and optional lexer `Location`. `Error::with_location` attaches source coordinates. Internal `format_err!` and `bail!` macros create or return errors.

## Control flow
Display prints 1-based `line:column` when a location exists, then the message. Lexer and parser code create errors without locations and attach locations at failure sites.

## Dependencies
Uses `std::fmt` and crate-local `lexer::Location`.

## Integration points
`lexer.rs` returns location-aware errors for invalid characters and literals. `parser.rs` uses both the local parser `bail!` macro and this module’s `format_err!`.

## Risks
The public `Error` fields are crate-private, so consumers can display but not inspect structured location data. Error messages are plain strings and may be relied on by tests or tools informally.

## Test/build signals
No direct tests. Smoke parsing in `lib.rs` and command-line conversion in `ungrammar2json` exercise display and propagation.
