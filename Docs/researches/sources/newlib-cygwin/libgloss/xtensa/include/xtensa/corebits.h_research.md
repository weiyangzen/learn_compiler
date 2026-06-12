# Research: sources/newlib-cygwin/libgloss/xtensa/include/xtensa/corebits.h

## Purpose

`corebits.h` defines Xtensa special-register bit fields and exception cause constants used by startup and vector code.

## Important APIs/Data Structures

- Exception constants include `EXCCAUSE_ILLEGAL`, `EXCCAUSE_SYSCALL`, `EXCCAUSE_ALLOCA`, divide-by-zero, TLB/cache protection, and coprocessor-disabled causes.
- Processor status macros include `PS_WOE`, `PS_CALLINC`, `PS_OWB`, `PS_RING`, `PS_UM`, `PS_EXCM`, and `PS_INTLEVEL`.
- Also defines debug, memory-error, and memory-control masks.

## Control Flow

There is no runtime flow; constants are substituted into assembly and C code.

## Dependencies

It is consumed by `crt1-boards.S`, `crt1-sim.S`, and exception-vector code.

## Integration Points

The file centralizes ISA bit definitions so startup code can initialize `PS` and vector handlers can classify exceptions.

## Risks

Several macros near memory error handling are incomplete placeholders, so consumers must avoid relying on them without verification. Incorrect bit values break privileged-state setup.

## Test/Build Signals

Build signal is successful assembly of Xtensa startup/vector sources. Runtime signal is valid PS configuration and correct alloca exception classification.
