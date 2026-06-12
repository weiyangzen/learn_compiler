# Research: sources/newlib-cygwin/libgloss/rl78/crt0.S

## Purpose
RL78 startup and interrupt-vector source that initializes runtime state, invokes constructors, calls `main`, and supports finalization metadata.

## Important APIs/Data Structures
Exports `_interrupt_vector_table`, `__csstart`, `_start`, `_rl78_run_preinit_array`, `_rl78_run_init_array`, `_rl78_run_fini_array`, `__rl78_init`, `__rl78_fini`, and `___dso_handle`. It references linker arrays and RL78 vector entries.

## Control Flow
The reset/vector path branches to `_start`; startup sets required registers/segments, runs preinit/init arrays, calls `_main`, and provides helper loops for fini-array execution.

## Dependencies
Depends on RL78 assembler syntax, linker script symbols, interrupt vector layout, and C runtime array conventions.

## Integration Points
Built as `crt0.o` and paired with `crtn.o`; `gcrt0.o` enables profiling variants.

## Risks
Vector placement and section addresses are hardware-critical. Constructor/finalizer ordering depends on linker-provided boundaries.

## Test/Build Signals
Successful assembly/link of RL78 programs with global constructors and correct reset-to-main execution are the useful signals.
