# Research: sources/newlib-cygwin/libgloss/mips/hal/mips_excpt_handler.c

## Purpose
Default HAL exception handler, with quiet or verbose builds, UHI syscall/break handling, optional boot-handler chaining, and floating-point flush-to-zero recovery.

## Important APIs/data structures
Exports either `__exception_handle_verbose` or `__exception_handle_quiet` depending on `VERBOSE_EXCEPTIONS`. Operates on `struct gpctx`, exception codes, UHI helpers, weak `__flush_to_zero`, and linker symbol `__use_excpt_boot`.

## Control flow
The handler switches on exception code, optionally writes diagnostic text, handles UHI boot failures and syscalls, lets UHI process breakpoints, enables flush-to-zero once for FP/MSA unimplemented-operation cases, dumps registers in verbose mode, and finally asks UHI to handle or aborts by setting EPC to `__exit` with exit code 255.

## Dependencies
Depends on libc `write`/`strlen`, MIPS CPU/FPA/HAL headers, UHI syscall helpers, and boot exception helpers.

## Integration points
Called from `mips_excpt_entry.S` through `_mips_handle_exception` aliases in the HAL.

## Risks
Verbose output inside exception context can recurse if I/O faults. Modifying EPC to `__exit` assumes that symbol is callable and safe from the current context.

## Test/build signals
Test quiet and verbose builds, UHI syscall handling, breakpoint handling, FP/MSA flush-to-zero, and representative fatal exceptions.
