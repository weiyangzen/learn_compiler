# Research: sources/newlib-cygwin/newlib/libc/iconv/Makefile.inc

## Purpose
This makefile fragment wires the top-level iconv implementation, generated dependency outputs, documentation, data files, and subdirectory makefile fragments into the newlib build. It controls whether iconv data and implementation pieces are included based on build options.

## Important APIs/data structures
- `ENABLE_NEWLIB_ICONV` gates installation of iconv data and inclusion of compiled iconv sources.
- `cctdir` and `cct_DATA` install `%D%/encoding.aliases` under `$(datadir)/iconv_data`.
- `LIBC_CHAPTERS` gains `%D%/iconv.tex` for documentation.
- `%C%_mkdeps_outputs` lists generated files such as `iconv.m4`, ccs/ces generated headers and source files, aliases, and encoding names.
- `noinst_DATA` includes generated outputs so the build tracks them without installing them directly.

## Control flow
The fragment first conditionally declares iconv data installation when iconv is enabled. It always adds the iconv documentation chapter and declares the generated outputs. A make rule regenerates those outputs from `ces/mkdeps.pl` and `lib/encoding.deps`, guarded by maintainer-mode substitution. It then includes the `ces`, `ccs`, and `lib` subdirectory fragments. The compiled iconv portions from those subfragments are further controlled by `ENABLE_NEWLIB_ICONV`.

## Dependencies
The fragment depends on automake variables such as `$(top_srcdir)`, `$(srcdir)`, `$(AM_V_GEN)`, `noinst_DATA`, and `LIBC_CHAPTERS`. It depends on `%D%/ces/mkdeps.pl`, `%D%/lib/encoding.deps`, and the included `ces/Makefile.inc`, `ccs/Makefile.inc`, and `lib/Makefile.inc`.

## Integration points
This file is the top-level build integration point for newlib iconv. It connects generated encoding metadata to configure-time files, includes the subordinate character-encoding-system, coded-character-set, and library build fragments, and makes `encoding.aliases` available as installed iconv data when iconv is enabled.

## Risks
Generated files can become stale if `mkdeps.pl` or `encoding.deps` changes and maintainer-mode regeneration is not run. The fragment mixes source-tree generated outputs with build variables, so source/build directory assumptions matter. If `ENABLE_NEWLIB_ICONV` is disabled, documentation and generated-output tracking remain present while data installation and implementation source inclusion are gated.

## Test/build signals
Build logs should show `mkdeps.pl` running when generated outputs are out of date in maintainer mode. Configure/build tests should compare iconv-enabled and disabled builds, verify that `encoding.aliases` is installed only when enabled, and confirm that the included subdirectory fragments contribute their expected sources.
