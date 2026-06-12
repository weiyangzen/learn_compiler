# Research: sources/nasm/test/objlink.c

## Purpose
C harness for the OMF object test that calls NASM-generated code and checks shared symbols/common data.

## Important APIs/Data Structures
The harness defines functions `main` and globals `text`. It imports NASM/OMF-side symbols `void function(int8_t *)`, `int bsssym, commvar`, `void *selfptr`, `void *selfptr2`, including code entry points, common variables, BSS variables, and self-referential pointers.

## Control Flow
`main()` prints pointer comparisons, initializes shared variables, calls the assembly `function(text)`, and then reports whether assembly-side increments/decrements produced the expected values. The program is intentionally linear so object/linkage behavior is the signal rather than C control-flow complexity.

## Dependencies
This file depends on a 16-bit large-model-capable C toolchain as described in the comments, standard C headers, and `objtest.asm` providing the external function and data symbols with compatible names and memory model conventions.

## Integration Points
It links with the OMF object produced from `objtest.asm` to validate NASM's Microsoft `.OBJ` output in an executable C program.

## Risks
Pointer printing casts through `int32_t`, matching the historical test environment rather than modern hosted C portability. Name decoration, memory model, and common/BSS layout must match the assembler object or the test can fail at link time before runtime checks execute.

## Test/Build Signals
A passing signal is successful assembly, link with the C harness, two visible `hello, world` prints, matching self-pointer expectations, and final values `0xF00E` and `0xD00E` for the shared variables.
