# Research: sources/newlib-cygwin/libgloss/moxie/Makefile.inc

## Purpose
This Moxie make fragment builds simulator and QEMU-hosted board-support libraries and conditionally installs `crt0.o`.

## Important APIs/Data Structures
Build products/libraries: `%D%/libsim.a`, `%D%/libqemu.a`. Installed data starts with: `\`, `%D%/crt0.o`. Source-list assignments present: 3.

## Control Flow
Automake includes this fragment while generating the target libgloss build; variables append target data files, object sources, library source lists, and preprocessor flags.

## Dependencies
It depends on the surrounding libgloss Automake infrastructure, `%D%`/`%C%` substitutions, multilib install variables, and any conditionals named in the fragment.

## Integration Points
It installs Moxie linker scripts outside multilib subdirs, builds `libsim.a` from SWI wrappers, and builds `libqemu.a` from QEMU UART/RTC helpers plus shared stubs.

## Risks
Omitting a source here can leave Newlib hooks unresolved; installing the wrong linker script or CRT object can produce images with invalid entry points or memory maps.

## Test/Build Signals
This is itself a build signal: validate by regenerating/configuring libgloss for the target and confirming the listed objects, libraries, and linker scripts are produced and installed.
