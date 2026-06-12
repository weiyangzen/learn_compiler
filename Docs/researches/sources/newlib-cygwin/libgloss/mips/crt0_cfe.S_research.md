# Research: sources/newlib-cygwin/libgloss/mips/crt0_cfe.S

## Purpose
Startup object for applications launched by CFE firmware. It prepares GP, FP mode, BSS, stack, constructors, arguments, `main`, and exit back to CFE.

## Important APIs/data structures
Defines `_start`, `_zerobss`, `_stackinit`, `_crt0init`, and `_exit`. Uses `_gp`, `_fbss`, `_end`, `_lstack`, `_init`, `_fini`, `atexit`, `exit`, `hardware_init_hook`, `software_init_hook`, and CFE helper functions.

## Control flow
Entry preserves CFE argument registers until `__libcfe_init`, sets GP and optional FPU status, clears BSS, creates a temporary stack, obtains the real stack from CFE memory initialization, runs hooks and constructors, calls `main(0,NULL,NULL)`, then `exit`. `_exit` runs profiling cleanup and hardware exit hook before `__libcfe_exit`.

## Dependencies
Depends on `regs.S`, CFE startup register contract, CFE C helpers, and standard newlib init/fini functions.

## Integration points
This file bridges CFE firmware entry to the C runtime and pairs with `cfe.c`/`cfe_mem.c`.

## Risks
Old MIPS ABI stack argument slots are manually reserved. Hard-float status setup must match compiler FP ABI. CFE entry registers must survive until `__libcfe_init`.

## Test/build signals
Build rejects embedded PIC. Runtime validation is a CFE-launched program that prints, allocates, runs constructors/destructors, and exits with a status.
