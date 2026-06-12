# Research: sources/nasm/asm/quote.h

## Purpose
Declares NASM quoting and unquoting helpers and the constants used to distinguish NASM backquoted strings from C-style double-quoted strings.

## Important APIs/data structures
Exports `nasm_quote`, `nasm_quote_cstr`, `nasm_unquote_anystr`, `nasm_unquote`, `nasm_unquote_cstr`, and `nasm_skip_string`. Defines `OKCTL`, `BADCTL`, `STR_C`, and `STR_NASM`; the control masks determine which control characters are permitted for C-string use.

## Control flow
This header has no runtime flow. It establishes the caller-facing contract that unquoting may return lengths containing embedded NUL bytes and may report the terminating quote through an end pointer.

## Dependencies
Includes `compiler.h` for integer, size, and attribute definitions used by the function prototypes and masks.

## Integration points
Included by `quote.c` and scanner code that must parse string tokens. The constants are consumed by `nasm_unquote_anystr` to choose quoting semantics.

## Risks
The `BADCTL` macro is a bitwise complement, so callers must treat it as a `uint32_t` control-bit mask. Passing immutable string storage to unquote functions would violate the in-place mutation contract.

## Test/build signals
Compile failures will surface wherever scanner or string utilities include the header. Behavioral tests should exercise both `STR_NASM` and `STR_C` paths plus `nasm_unquote_cstr` rejection behavior.
