# Research: sources/rust/library/proc_macro/src/escape.rs

## Purpose
Escapes byte strings for proc_macro literal/debug representations according to configurable quote and non-ASCII escaping options.

## Important APIs/Data Structures
Defines `EscapeOptions` with `escape_single_quote`, `escape_double_quote`, and `escape_nonascii`; public crate function `escape_bytes`; private helpers `escape_single_byte` and `escape_single_char`.

## Control Flow
If `escape_nonascii` is true, every byte is escaped byte-wise with ASCII escape rules. Otherwise, `escape_bytes` iterates UTF-8 chunks, escaping valid Unicode chars with `escape_debug` and invalid bytes with byte escaping. Quote options decide whether single and double quotes are left literal or escaped.

## Dependencies
Depends on standard `String`, `str::Utf8Chunks`, `u8::escape_ascii`, and `char::escape_debug`.

## Integration Points
Used by proc_macro literal formatting code to produce escaped string, byte string, char, or C string representations consistent with compiler expectations.

## Risks
Escaping rules are compatibility-sensitive for literal round-tripping, especially NUL, invalid UTF-8, non-ASCII bytes, control characters, quote characters, and combining marks. Option combinations must match the literal kind being rendered.

## Test/Build Signals
Signals come from proc_macro literal formatting and escaping tests. Mismatches appear as changed token/literal string output or parse failures after round-trip.
