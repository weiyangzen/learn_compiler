# Research: sources/newlib-cygwin/newlib/libc/posix/regerror.c

## Purpose
`regerror.c` converts regex error codes into human-readable messages and supports Henry Spencer extension conversions between error names and numbers.

## Important APIs/data structures
The public API is `size_t regerror(int errcode, const regex_t *preg, char *errbuf, size_t errbuf_size)`. The static `rerrs[]` table maps regex error codes to symbolic names and explanation strings. Static helper `regatoi` implements `REG_ATOI` by reading a symbolic name from `preg->re_endp`.

## Control flow
`regerror` masks off `REG_ITOA`, handles `REG_ATOI` specially, otherwise searches `rerrs` for the target code. With `REG_ITOA`, it returns a symbolic name or synthetic `REG_0x...`; otherwise it returns the explanation. It computes the required length including NUL, copies a truncated or full string into `errbuf` when space is provided, and returns the required length.

## Dependencies
The file is excluded under `_NO_REGEX`. It includes regex, stdio, string, limits, stdlib, and `utils.h` for assertions and compatibility macros.

## Integration points
`regcomp.c` and `regexec.c` return the error codes described here. Applications call `regerror` after failed regex compilation or execution to obtain messages.

## Risks
`REG_ATOI` depends on `preg->re_endp` containing a valid string, which is an extension path rather than normal POSIX use. Truncation must always NUL-terminate when `errbuf_size > 0`. The table must stay synchronized with regex error constants.

## Test/build signals
Tests should cover every known error code, unknown codes, zero-length output buffer, truncation, `REG_ITOA`, and `REG_ATOI`. Build signals include exclusion under `_NO_REGEX` and correct declaration from `<regex.h>`.
