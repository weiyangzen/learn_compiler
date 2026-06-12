# Research: sources/yasm/Makefile.am

## Purpose
This is Yasm's top-level Automake build file, wiring sub-includes, library/frontend targets, generated sources, distribution contents, version files, and Python-backed install hooks.

## Important APIs/Data Structures
Important variables include `SUBDIRS`, `ACLOCAL_AMFLAGS`, `AM_YFLAGS`, `AM_CFLAGS`, `bin_PROGRAMS`, `lib_LIBRARIES`, `libyasm_a_SOURCES`, `BUILT_SOURCES`, `EXTRA_DIST`, `CONFIG_CLEAN_FILES`, and hooks such as `dist-hook`, `distclean-local`, `all-local`, `install-exec-hook`, and `uninstall-hook`.

## Control Flow
Automake includes component make fragments for tools, libyasm, modules, frontends, and m4; accumulates a large `EXTRA_DIST` list for alternate build systems and project files; generates version files via `YASM-VERSION-GEN.sh`; builds `genstring` with build compiler variables; and defines cleanup/install hooks.

## Dependencies
Depends on Autotools/Automake, included `Makefile.inc` fragments, build compiler variables, and generated version/header scripts.

## Integration Points
This is the central Autotools integration point for Yasm, tying library archives, frontends, tests, CMake files, Visual Studio/DJGPP support files, and distribution packaging together.

## Risks
Distribution lists are long and manually maintained, so missing files are easy. Autotools and CMake metadata can drift. Build-vs-host compiler handling for generated tools must stay correct for cross builds.

## Test/Build Signals
Signals include successful `./autogen.sh`, `make`, `make check`, `make dist`, and `make distcheck`.
