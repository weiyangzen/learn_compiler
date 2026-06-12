# Research: sources/nasm/asm/stdscan.c

## Purpose
Implements NASM's standard lexical scanner used by parser logic and some output formats. It turns an input line buffer into `struct tokenval` tokens.

## Important APIs/data structures
Defines opaque `struct stdscan_state`, `struct token_stack`, temporary allocation storage, and scanner state `scan`. Public functions include `stdscan_set`, `stdscan_get`, `stdscan_tell`, `stdscan_reset`, `stdscan_cleanup`, `stdscan_pushback`, and `stdscan`.

## Control flow
`stdscan` first drains pushback tokens, skips whitespace, handles end-of-line, then delegates to `stdscan_token`. Tokenization recognizes identifiers/keywords through `nasm_token_hash`, `$`/`$$`, numbers through `readnum`, floats, quoted strings through `nasm_unquote`, brace decorators through `stdscan_parse_braces`, comments, multi-character operators, and single-character tokens.

## Dependencies
Depends on character classification (`nctype.h`), numeric parsing, error/warning APIs, string unquoting, instruction/register metadata, and generated token hash output.

## Integration points
Feeds parser expression and instruction parsing. `tokhash.pl` generates the `nasm_token_hash` implementation declared in `stdscan.h` and used here.

## Risks
Global scanner state is not reentrant. Temporary storage is scanner-owned and cleared on reset. Brace-token OR behavior and AVX decorator handling are easy to regress.

## Test/build signals
Tests should cover identifiers, escaped `$` symbols, every numeric form, string errors, brace decorators, comments, pushback, and scanner state save/restore.
