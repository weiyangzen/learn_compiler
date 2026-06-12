# Research: sources/newlib-cygwin/libgloss/mep/Makefile.in

## Purpose
Makefile template for building MeP libgloss startup files and simulator BSP objects.

## Important APIs/Data Structures
Defines `CRT`, `SIM_BSP`, compiler/tool variables, `.S.o` rules, install targets, and object dependencies for `syscalls.o`, `sbrk.o`, `crt0.o`, `crtn.o`, and simulator variants.

## Control Flow
Configure substitutes tool paths and directories. `all` builds startup and simulator support objects; `install` copies objects to the target library directory; clean/distclean remove generated files.

## Dependencies
Depends on autoconf substitutions, newlib build variables, MeP assembler support, and linker expectations for CRT variants.

## Integration Points
Coordinates the C/assembly files in this MeP subset into installable runtime artifacts.

## Risks
Variant startup objects share sources through preprocessor defines, so dependency drift can build the wrong mode. Tool fallback paths must match the combined binutils/newlib build tree.

## Test/Build Signals
`make all` should produce the configured CRT and `SIM_BSP`; `make install` should install the same artifacts in the target lib directory.
