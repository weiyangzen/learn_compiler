# Research: sources/newlib-cygwin/libgloss/mn10300/Makefile.inc

## Purpose
This MN10300 make fragment builds generic, simulator, and Cygmon/RedBoot-oriented board-support variants.

## Important APIs/Data Structures
Build products/libraries: `%D%/libeval.a`, `%D%/libcygmon.a`. Installed data starts with: `\`. Source-list assignments present: 3.

## Control Flow
Automake includes this fragment while generating the target libgloss build; variables append target data files, object sources, library source lists, and preprocessor flags.

## Dependencies
It depends on the surrounding libgloss Automake infrastructure, `%D%`/`%C%` substitutions, multilib install variables, and any conditionals named in the fragment.

## Integration Points
It installs `crt0.o`, `crt0_cygmon.o`, and `crt0_redboot.o`, builds common syscall sources into target libraries, and gates Cygmon-specific linker scripts/libraries with `MN10300_BUILD_LIBCYGMON`.

## Risks
Omitting a source here can leave Newlib hooks unresolved; installing the wrong linker script or CRT object can produce images with invalid entry points or memory maps.

## Test/Build Signals
This is itself a build signal: validate by regenerating/configuring libgloss for the target and confirming the listed objects, libraries, and linker scripts are produced and installed.
