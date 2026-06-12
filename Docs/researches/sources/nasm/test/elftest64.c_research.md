# Research: sources/nasm/test/elftest64.c

## Purpose
C harness for the ELF64 shared-library/object examples. It checks exported functions, mutable and string globals, common variables, and 64-bit pointer-sized output.

## Important APIs/Data Structures
The important C-facing API surface is function definitions `lrotate`, `greet_s`, `greet_m`, `main`, assembly-provided declarations `lrotate`, `greet_s`, `greet_m`, `selfptr`, `textptr`, `integer`, library calls `printf`, and standard headers `stdio.h`, `inttypes.h`. The data structures are plain C scalar declarations matching assembly symbols, especially integer and pointer-sized values used to verify relocation and calling-convention behavior.

## Control Flow
The harness enters through `main`, prints a sequence of observations, calls assembly functions where declared, reads assembly-defined globals/common symbols, and returns normally. It has no complex internal algorithm; its value is in forcing the linked assembly object to satisfy C ABI expectations at compile, link, and runtime.

## Dependencies
This file depends on the C standard library headers `stdio.h`, `inttypes.h`, a C compiler, the platform linker, and the paired assembly fixture symbols. Related selected files: sources/nasm/test/elf64so.asm, sources/nasm/test/elfso.asm.

## Integration Points
Integration occurs at link time: unresolved `extern` declarations must be provided by the matching NASM object, and the resulting executable or shared-library test confirms symbol names, sizes, and call ABI compatibility. The file also serves as documentation for how the assembly fixture is expected to be consumed from C.

## Risks
The main risks are ABI drift between the assembly and C declarations, pointer-size differences between 32-bit and 64-bit builds, platform-specific symbol decoration, and output text that can vary if object layout or integer widths change.

## Test/Build Signals
Useful signals are successful C compilation, successful link with the paired object, no unresolved externals, and runtime output that reaches every `printf` call. Test directives are not embedded in this C file, so build orchestration must come from the companion assembly comments or the surrounding test harness.
