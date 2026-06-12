# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/Makefile.inc

## Purpose
Controls inclusion of the core iconv library sources in newlib's libc build. It gates the iconv library behind `ENABLE_NEWLIB_ICONV` and EL/IX level checks.

## Important APIs/data structures
The build fragment adds `aliasesi.c`, `ucsconv.c`, `nullconv.c`, `iconv.c`, `aliasesbi.c`, and `iconvnls.c` to `libc_a_SOURCES`. It also registers `%D%/iconv.def` in `LIBC_CHEWOUT_FILES` for documentation extraction.

## Control flow
Automake conditionals first check whether iconv is enabled, then exclude the implementation at EL/IX level 1. No runtime logic is present.

## Dependencies
Depends on build-system conditionals `ENABLE_NEWLIB_ICONV` and `ELIX_LEVEL_1`. The listed C sources in this report set are the direct build dependencies.

## Integration points
This is the build bridge that makes public `iconv.h` declarations resolve to libc implementations. It also ties `iconv.c` documentation comments into generated documentation through `iconv.def`.

## Risks
Headers may still be installed or included even when this fragment omits the implementation, producing link-time failures if configuration expectations are wrong. Generated alias tables must remain in sync with selected encodings because this fragment compiles them as ordinary sources.

## Test/build signals
A configured build with iconv enabled and not EL/IX level 1 should compile all six listed sources into libc. A minimal EL/IX level 1 build should omit them. Documentation generation should see `%D%/iconv.def`.
