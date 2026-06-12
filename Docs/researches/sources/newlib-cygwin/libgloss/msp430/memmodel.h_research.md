# Research: sources/newlib-cygwin/libgloss/msp430/memmodel.h

## Purpose
This MSP430 header abstracts near/far memory-model differences for startup assembly.

## Important APIs/Data Structures
Macros/constants: `call_`, `ret_`, `mov_`, `movx_`, `br_`, `cmp_`, `add_`, `PTRsz`. Declared data/functions: none visible in this file.

## Control Flow
Assembly sources use its branch, call, move, and return macros so the same CRT fragments can be assembled for different MSP430 code/data models.

## Dependencies
It depends on MSP430 assembler predefines describing the selected memory model.

## Integration Points
All MSP430 CRT and syscall assembly includes this file to keep startup code model-independent.

## Risks
Incorrect memory-model detection can emit calls or data moves that truncate addresses on large-memory devices.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MSP430 `Makefile.inc`/CRT ordering should assemble this with the selected memory model, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
