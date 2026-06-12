# Research: sources/newlib-cygwin/newlib/libc/include/iconv.h

## Purpose
This public header declares charset conversion descriptor type and iconv APIs.

## Important APIs/data structures
It typedefs `iconv_t` to `_iconv_t` from `sys/_types.h`. It declares public `iconv_open`, `iconv`, and `iconv_close` when `_REENT_ONLY` is not defined, plus reentrant `_iconv_open_r`, `_iconv_r`, and `_iconv_close_r` unconditionally.

## Control flow
There is no runtime logic. Applications open a descriptor, perform one or more buffer conversions, then close the descriptor.

## Dependencies
It includes `_ansi.h`, `reent.h`, `sys/types.h`, and `sys/_types.h`.

## Integration points
The declarations are implemented by `iconv.c`. Locale/NLS internals use the reentrant forms and the same `iconv_t` descriptor ABI.

## Risks
The public `iconv` prototype uses `char **`, while `_iconv_r` uses `const char **` for input. Callers must manage pointer and byte-count updates exactly as specified.

## Test/build signals
Compile tests should include public and `_REENT_ONLY` builds. Runtime tests should open, convert, reset, and close descriptors for representative encodings.
