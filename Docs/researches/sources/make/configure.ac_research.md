# Research: sources/make/configure.ac

## Purpose
Autoconf input that configures GNU Make's host features, optional components, generated files, and build conditionals.

## Important APIs/data structures
Defines package metadata, initializes Automake/gettext/gnulib, checks compilers and tools, probes headers/types/functions, computes timestamp precision, optional Guile, Customs, jobserver, load support, posix_spawn, SCCS support, Windows resources, `MAKE_HOST`, path separators, and generated output files.

## Control flow
Autoconf expands this into `configure`.  The generated script performs feature probes, sets cache variables, defines `src/config.h` macros, emits warnings for requested but unavailable features, and writes `build.cfg`, test config, Makefiles, and a build-script link.

## Dependencies
Depends on Autoconf 2.69+, Automake 1.16.1+, gnulib macros, gettext macros, optional pkg-config/Guile, platform libraries, and the custom macros in `gl/m4/acinclude.m4` and other m4 files.

## Integration points
This is the central bridge from host environment to GNU Make's C code and Automake build.  Its defines drive source conditionals throughout `src`, `lib`, and tests.

## Risks
Cross-compilation probe fallbacks can disable features such as high-resolution time or synchronous `posix_spawn`.  Optional feature requests must degrade clearly, and incorrect jobserver/load decisions affect core runtime behavior.

## Test/build signals
A successful `./configure` produces `src/config.h`, `build.cfg`, Makefiles, and warnings only where expected.  `make`, `build.sh`, and `make check` validate the configuration contract.
