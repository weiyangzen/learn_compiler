# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_error.rs

## Purpose
Defines the syntax diagnostic type used for tokenization, parsing, and validation failures.

## Important APIs/data structures
`SyntaxError(String, TextRange)` stores message and range. APIs are `new`, `new_at_offset`, `range`, and `with_range`. It implements `Display` by printing the message and implements `std::error::Error`.

## Control flow
Parser and validation code construct errors at ranges or offsets. Incremental reparsing shifts old and new errors using `with_range`.

## Dependencies
Depends only on `TextRange` and `TextSize`.

## Integration points
`Parse::errors` returns this type. `SyntaxTreeBuilder`, lexer error conversion, validation, and reparsing all produce or adjust it.

## Risks
Messages are unstructured strings, so callers cannot match stable diagnostic codes. Empty ranges from `new_at_offset` need renderer support.

## Test/build signals
Validation fixture dumps and incremental reparse equality tests compare syntax errors.
