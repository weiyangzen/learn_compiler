# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_exit.c

## Purpose
Implements emergency/runtime exit through UHI, with optional return-to-boot behavior.

## Important APIs/Data Structures
Exports `__exit(int exit_code)` and declares noreturn `__return_to_boot(int32_t exit_code)`. Uses operation `__MIPS_UHI_EXIT` and linker symbol `__use_excpt_boot`.

## Control Flow
When configured to use exception boot support, it can route to `__return_to_boot`; otherwise it issues the UHI exit syscall with the exit code in `$4` and operation in `$25`. If the syscall returns an error, it records errno and returns the status.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`. Depends on linker-provided policy symbols and UHI exit support.

## Integration Points
Declared by `hal.h` as the emergency exit API and used by runtime termination paths.

## Risks
Exit is expected to terminate under normal UHI hosts; returning may surprise callers. Linker symbols control path selection and must match the startup/boot model.

## Test/Build Signals
Run a program that calls `exit`/`__exit` and verify simulator exit code propagation. Also test links with and without exception-boot symbols.
