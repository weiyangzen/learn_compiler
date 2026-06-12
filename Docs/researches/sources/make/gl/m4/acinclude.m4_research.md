# Research: sources/make/gl/m4/acinclude.m4

## Purpose
Provides GNU Make-specific Autoconf macros that are folded into generated `aclocal.m4`.

## Important APIs/data structures
Defines `CF_NETLIBS`, `CF_RECHECK_FUNC`, `CF_UPPER`, and `AC_STRUCT_ST_MTIM_NSEC`.  These macros probe network libraries and discover the nanosecond field name in `struct stat`.

## Control flow
`CF_NETLIBS` checks functions in libc and then retries with libraries such as `nsl`, `socket`, `inet`, and `bsd`.  `AC_STRUCT_ST_MTIM_NSEC` iterates candidate field expressions by compiling a small program and defines `ST_MTIM_NSEC` on success.

## Dependencies
Runs inside Autoconf with shell, compiler, linker, and system headers.  `configure.ac` uses `CF_NETLIBS` for Customs support and `AC_STRUCT_ST_MTIM_NSEC` for timestamp precision.

## Integration points
Extends the generated configure script with probes not supplied directly by standard Autoconf for GNU Make's portability needs.

## Risks
Network library checks mutate `LIBS` and cache variables; wrong ordering can produce false positives or unnecessary libraries.  Timestamp field detection must track platform header variations.

## Test/build signals
Regenerating configure should include these macros without aclocal errors.  Configure output should report network library checks when Customs is enabled and a correct nanosecond field when available.
