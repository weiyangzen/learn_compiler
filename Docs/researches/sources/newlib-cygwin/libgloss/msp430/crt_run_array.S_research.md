# Research: sources/newlib-cygwin/libgloss/msp430/crt_run_array.S

## Purpose
This msp430 startup fragment initializes target runtime state before C code runs.

## Important APIs/Data Structures
Important symbols: `_msp430_run_done`. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
The fragment participates in MSP430 CRT sequencing through ordered `.crt_*` sections and helper macros from `memmodel.h`; depending on the file it clears BSS, moves data, runs arrays, calls `main`, or calls `exit`.

## Dependencies
It depends on MSP430 memory-model macros, linker-provided section bounds, and the ordered startup section convention used by the MSP430 linker scripts.

## Integration Points
It is assembled into the msp430 libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MSP430 `Makefile.inc`/CRT ordering should assemble this with the selected memory model, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
