# Research: sources/newlib-cygwin/newlib/libc/ssp/Makefile.inc

## Purpose
Collects stack-smashing protector and fortified object-size check sources, with stdio checks gated on stdio support and the whole set gated beyond EL/IX level 4.

## Important APIs/Data Structures
`%C%_ELIX_SOURCES`, `HAVE_STDIO_DIR`, nested `ELIX_LEVEL_*` conditionals, `libc_a_SOURCES`, and `LIBC_CHAPTERS`.

## Control Flow
General failure and stack-protector sources are listed first, string/memory checks are added next, stdio checks are added only with `HAVE_STDIO_DIR`, and the complete set is added to libc only when no EL/IX level 1 through 4 gate excludes it.

## Dependencies
Newlib make infrastructure, EL/IX configuration, stdio directory availability, and SSP documentation chapter generation.

## Integration Points
Controls compiler-emitted fortify and stack-protector helper symbol availability in libc.

## Risks
If compiler options emit `__*_chk` or `__stack_chk_fail` references while this fragment gates the sources out, linking fails. Stdio fortify helpers depend on stdio being built.

## Test/Build Signals
Build signals include SSP object inclusion for non-EL/IX-constrained builds and link tests with `-fstack-protector` or fortified headers.
