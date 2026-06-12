# Research: sources/yasm/tools/genmacro/genmacro.c

## Purpose
Build-time converter that embeds macro definition files as a C string array.

## Important APIs/Data Structures
Executable API is `genmacro <in> <out>`; key helper `escape()` quotes input lines and output symbol is `insn_macros`.

## Control Flow
Control flow is organized around C functions `main`. The file initializes local state, validates input or module state, calls libyasm or libc helpers, and returns status or generated output according to its role.

## Dependencies
Depends on the C compiler, libc, local headers shown in the include list, and any libyasm APIs referenced by the implementation.

## Integration Points
Integrates either as a build-time utility or as a Yasm module/plugin component compiled by the adjacent CMake or Automake rules.

## Risks
Main risks are fixed-size buffers, ownership of allocated data, old C portability assumptions, and API contract drift with libyasm or generated-source consumers.

## Test/Build Signals
Build success, successful execution of the relevant tool or module registration path, and downstream generated-output comparisons are the useful signals.
