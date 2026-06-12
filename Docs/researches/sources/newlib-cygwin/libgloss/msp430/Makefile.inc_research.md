# Research: sources/newlib-cygwin/libgloss/msp430/Makefile.inc

## Purpose
This msp430 build fragment declares which linker scripts, CRT objects, and libgloss libraries are installed for the target.

## Important APIs/Data Structures
Build products/libraries: `%D%/libsim.a`, `%D%/libnosys.a`, `%D%/libcrt.a`. Installed data starts with: `\`. Source-list assignments present: 4.

## Control Flow
Automake includes this fragment while generating the target libgloss build; variables append target data files, object sources, library source lists, and preprocessor flags.

## Dependencies
It depends on the surrounding libgloss Automake infrastructure, `%D%`/`%C%` substitutions, multilib install variables, and any conditionals named in the fragment.

## Integration Points
It is the integration point that decides whether the source files in `libgloss/msp430` become CRT objects, `libsim.a`, `libqemu.a`, `libgloss.a`, or installed linker scripts.

## Risks
Omitting a source here can leave Newlib hooks unresolved; installing the wrong linker script or CRT object can produce images with invalid entry points or memory maps.

## Test/Build Signals
This is itself a build signal: validate by regenerating/configuring libgloss for the target and confirming the listed objects, libraries, and linker scripts are produced and installed.
