# Research: sources/newlib-cygwin/newlib/libc/posix/cname.h

## Purpose
`cname.h` defines named character and collating-symbol mappings used by the regex compiler for bracket expressions.

## Important APIs/data structures
The header defines a static `cnames[]` table of `{ name, code }` pairs. It maps POSIX names such as `NUL`, `alert`, `backspace`, `space`, `left-brace`, `tilde`, and `DEL` to single-byte character codes.

## Control flow
The header itself has no control flow. `regcomp.c` searches the table while parsing bracket collating elements or equivalence/class syntax that names a character.

## Dependencies
The table assumes single-byte character codes and `NULL` availability from the including source. Like `cclass.h`, it is private to the regex compiler and has no include guard.

## Integration points
`regcomp.c` includes this file and uses the table in symbol parsing helpers such as `p_b_symbol` and `p_b_coll_elem`. It complements character-class parsing from `cclass.h`.

## Risks
The table is limited to named single-byte characters; it does not provide full locale collation support. Duplicate aliases are intentional, but incorrect ordering or termination can affect lookups. Codes are stored in `char`, so signedness must be handled carefully by consumers.

## Test/build signals
Regex compile tests should cover named controls, printable aliases, and DEL in bracket expressions. Build signals include successful static inclusion into `regcomp.c` without external symbol exposure.
