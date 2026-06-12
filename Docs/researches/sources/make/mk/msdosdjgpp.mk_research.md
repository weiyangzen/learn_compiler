# Research: sources/make/mk/msdosdjgpp.mk

## Purpose
Supplies MS-DOS DJGPP-specific overrides for GNU Make's `Basic.mk` build path.

## Important APIs/data structures
Defines object/executable suffixes, `CC=gcc`, path conversion `P2W`, added loadavg/glob sources, built gnulib headers, default `INCLUDEDIR`, `LIBDIR`, `LOCALEDIR`, DOS command templates, and a config header copy rule from `src/configh.dos`.

## Control flow
There are no complex conditionals; the file extends source/header lists and maps mkdir/delete/copy to `command.com` recipes.

## Dependencies
Depends on DJGPP GCC, DOS command shell, `Basic.mk`, `src/configh.dos`, and the vendored glob/loadavg compatibility code.

## Integration points
Enables a non-Autotools build path for DOS targets where configure may not be available.

## Risks
Hard-coded `c:/djgpp` paths may not match local installations.  DOS command length and path conversion limitations can affect larger builds.

## Test/build signals
A DJGPP Basic.mk build should copy the DOS config header, compile with `.o` objects, link `make.exe`, and locate include/lib/locale paths as configured.
