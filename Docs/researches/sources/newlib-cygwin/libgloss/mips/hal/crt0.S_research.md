# Research: sources/newlib-cygwin/libgloss/mips/hal/crt0.S

## Purpose
General HAL startup and exit object for MIPS bare-metal programs.

## Important APIs/data structures
Defines `_start`, `zerobss`, `init`, and `_exit`. Uses `__temp_space`, temporary stack `__lstack`, RAM extent storage, weak `__register_excpt_handler`, optional ABI flags section, hooks, `__getargs`, and `__convert_argv_pointers`.

## Control flow
Startup saves incoming args, optionally registers exception handling, derives CP0 Status/Config from `.MIPS.abiflags` or compiler flags, sets GP, zeros BSS, chooses a stack from `__stack` or `_get_ram_range`, runs hooks and constructors, restores/gets args, calls `main`, then `exit`. `_exit` runs hardware exit hook, calls `__exit`, and breaks if it returns.

## Dependencies
Depends on MIPS headers, `abiflags.S`, linker symbols, `_get_ram_range`, and newlib init/fini.

## Integration points
Central runtime entry for the HAL library and exception boot modules.

## Risks
Status register setup is subtle across MIPS ISA levels, FP ABIs, MSA, DSP, and 64-bit addressing. Stack probing reads `-4(t0)` to validate memory and can fault if RAM information is wrong.

## Test/build signals
Test across soft/hard float, MIPS32/64, with and without `.MIPS.abiflags`, argument providers, and exception handler registration.
