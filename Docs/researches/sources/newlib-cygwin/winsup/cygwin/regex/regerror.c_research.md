# Research: sources/newlib-cygwin/winsup/cygwin/regex/regerror.c

## Purpose

`regex/regerror.c` converts regex error codes to human-readable messages or symbolic names. It implements the POSIX `regerror` API plus internal `REG_ITOA` and `REG_ATOI` conversions.

## Important APIs/Data Structures

The public API is `regerror(int errcode, const regex_t *preg, char *errbuf, size_t errbuf_size)`.

The central data structure is static `rerrs[]`, an array mapping `REG_*` error codes to symbolic names and explanatory strings. Helper `regatoi` maps a symbolic name stored in `preg->re_endp` back to a numeric error string for `REG_ATOI`.

## Control Flow

`regerror` masks off `REG_ITOA` to find the target error code, then either calls `regatoi`, searches `rerrs`, returns a symbolic code string for `REG_ITOA`, or returns the explanatory message. It computes the full required length including the trailing NUL, then copies or truncates into `errbuf` if a buffer was supplied.

`regatoi` linearly scans `rerrs` for `preg->re_endp` and returns either the decimal code string or `"0"` for unknown names.

## Dependencies

This file depends on regex public error constants, `regex_t`, C string formatting/copying functions, and assertions. It expects `preg->re_endp` to be meaningful when `REG_ATOI` is requested.

## Integration Points

`regcomp` and `regexec` return error codes that callers can pass to `regerror`. The special conversion flags are useful for regex test tools and compatibility interfaces that need symbolic-to-numeric or numeric-to-symbolic conversions.

## Risks

Unknown error codes produce the generic table terminator explanation unless `REG_ITOA` is used, where they become `REG_0x...`. `REG_ATOI` depends on `preg` and `preg->re_endp`; invalid pointers are not guarded here. Truncation is POSIX-style but callers must use the returned length to retry.

## Test/Build Signals

Tests should cover known error messages, zero-sized buffers, truncation with NUL termination, returned required length, `REG_ITOA` for known and unknown codes, and `REG_ATOI` for known and unknown names. Build coverage should ensure the error table matches the public regex constants.
