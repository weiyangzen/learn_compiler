# Research: sources/newlib-cygwin/libgloss/nios2/Makefile.inc

## Purpose
This Nios II make fragment installs the QEMU-hosted linker script and builds `libnios2.a` for semihosted I/O.

## Important APIs/Data Structures
Build products/libraries: `%D%/libnios2.a`. Installed data starts with: `\`. Source-list assignments present: 1.

## Control Flow
Automake includes this fragment while generating the target libgloss build; variables append target data files, object sources, library source lists, and preprocessor flags.

## Dependencies
It depends on the surrounding libgloss Automake infrastructure, `%D%`/`%C%` substitutions, multilib install variables, and any conditionals named in the fragment.

## Integration Points
It compiles the listed `io-*` hosted syscall files with `-DHOSTED=1`, alongside `crt0.S`, `getpid.c`, `kill.c`, and `sbrk.c`.

## Risks
Omitting a source here can leave Newlib hooks unresolved; installing the wrong linker script or CRT object can produce images with invalid entry points or memory maps.

## Test/Build Signals
This is itself a build signal: validate by regenerating/configuring libgloss for the target and confirming the listed objects, libraries, and linker scripts are produced and installed.
