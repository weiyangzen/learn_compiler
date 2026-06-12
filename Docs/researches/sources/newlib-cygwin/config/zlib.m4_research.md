# Research: sources/newlib-cygwin/config/zlib.m4

## Purpose

`zlib.m4` chooses whether a build should use the in-tree zlib or an installed system zlib. It exports include and library-directory flags for Makefiles.

## Important APIs and Data Structures

- `AM_ZLIB` is the only macro.
- It parses `--with-system-zlib`.
- It substitutes `zlibdir` and `zlibinc`.

## Control Flow

The macro defaults to the sibling in-tree zlib, setting `zlibdir="-L$(top_builddir)/../zlib"` and `zlibinc="-I$(top_srcdir)/../zlib"`. If the user passes `--with-system-zlib=yes`, both variables are cleared so normal system include/library search paths are used.

## Dependencies

It depends on the combined-tree layout containing `../zlib` and on user configure option state. It does not itself test for zlib headers or linkability.

## Integration Points

Generated Makefiles use `zlibdir` and `zlibinc` when compiling/linking zlib consumers. The macro lets GCC/newlib-cygwin components switch between bundled and system compression libraries.

## Risks

Because no compile or link probe is performed, an explicit system-zlib request can fail later if headers or libraries are missing. The default assumes a sibling zlib build exists; standalone checkouts may need `--with-system-zlib`.

## Test and Build Signals

Configure substitutions should either point to `../zlib` or be empty for system zlib. Build validation is successful compilation of zlib consumers and link lines that resolve zlib symbols from the intended source.
