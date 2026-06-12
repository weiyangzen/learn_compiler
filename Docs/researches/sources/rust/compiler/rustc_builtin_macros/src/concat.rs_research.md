# Research: sources/rust/compiler/rustc_builtin_macros/src/concat.rs

## Purpose
Implements `concat!`, concatenating literal arguments into a single string literal at compile time.

## Important APIs/Data Structures
- `expand_concat` is the macro entry point.
- Uses `get_exprs_from_tts` to parse macro arguments as expressions.
- Handles `LitKind` variants for string, float, char, int, bool, and errors.

## Control flow
After parsing expressions, the expander iterates over each expression and appends allowed literal representations to an accumulator string. It supports negative numeric literals through a unary-minus pattern. Byte strings, bytes, C strings, included bytes, non-literals, and literal parse errors produce diagnostics. If all inputs are valid, it returns a def-site string literal expression.

## Dependencies
Uses rustc AST literal handling, `report_lit_error`, `ExtCtxt`, `MacEager`, local `errors`, and utility `get_exprs_from_tts`.

## Integration points
Serves as the builtin macro implementation for `concat!` and feeds a generated interned `Symbol` string into the AST. It complements `concat_bytes!` for byte-oriented concatenation.

## Risks
Literal formatting must match language expectations, especially negative numeric literals and floats. C strings and byte strings need distinct diagnostics. Accumulating diagnostics while avoiding cascades depends on `missing_literal` and `guar` handling.

## Test/build signals
Tests should cover every accepted literal kind, negative numerics, byte/bytestring/C-string rejection, nonliteral rejection, malformed literals, and output span/hygiene behavior.
