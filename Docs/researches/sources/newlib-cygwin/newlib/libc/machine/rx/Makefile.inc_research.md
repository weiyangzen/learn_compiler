# Research: sources/newlib-cygwin/newlib/libc/machine/rx/Makefile.inc

## Purpose
Adds RX machine-specific assembly implementations to the newlib libc build.

## Important APIs/data structures
Appends `setjmp.S`, string routines, and memory routines to `libc_a_SOURCES`.

## Control flow
No runtime flow. The make fragment selects RX optimized assembly files for archive construction.

## Dependencies
Depends on newlib make `%D%` expansion and RX assembler support.

## Integration points
Build entry for all RX files in this work item.

## Risks
Missing or misspelled entries cause generic or unresolved symbols. All listed symbols use RX ABI leading underscores.

## Test/build signals
RX libc builds should assemble every listed file and link programs using memory, string, and setjmp APIs.
