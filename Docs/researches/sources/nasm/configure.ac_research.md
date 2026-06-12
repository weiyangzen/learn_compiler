# Research: sources/nasm/configure.ac

## Purpose
Defines NASM's Autoconf configuration script, probing compiler, platform, library, tool, warning, optimization, and portability features.

## Important APIs/data structures
Uses standard Autoconf macros plus project macros such as `PA_CROSS_COMPILE`, `PA_PROG_CC`, `PA_ADD_CFLAGS`, `PA_OPTION_DEBUG`, `PA_LIBEXT`, `PA_VARIADIC_MACROS`, `PA_HAVE_FUNC`, `PA_FUNC_SNPRINTF`, `PA_ENDIAN`, `PA_COMMON_ATTRIBUTES`, `PA_OPTION_GC`, `PA_OPTION_LTO`, and `PA_CHECK_BAD_STDC_INLINE`.

## Control flow
Initializes package metadata and config headers, disables Wine-assisted false native runs, probes compiler standards and flags, handles zlib selection, checks tools and documentation utilities, probes headers/functions/types/endian helpers, adds warning and sanitizer/LTO/GC options, then emits Makefiles.

## Dependencies
Requires Autoconf 2.71 or later and macros under `autoconf/m4`. It also uses helper scripts under `autoconf/helpers` and optional external zlib.

## Integration points
Generates `configure`, `config/config.h`, `Makefile`, `doc/Makefile`, `misc/Makefile`, and `test/Makefile`. Its feature defines drive portability headers and fallback code throughout NASM.

## Risks
Probe ordering matters because `-Werror` flags can break old-style feature checks. zlib path handling, cross-compilation, and compiler-specific warning flags are sensitive to environment.

## Test/build signals
Primary signals are successful `autogen.sh`, `./configure`, and `make` on supported Unix and cross targets. Config logs should show expected feature defines and no accidental Wine execution during cross builds.
