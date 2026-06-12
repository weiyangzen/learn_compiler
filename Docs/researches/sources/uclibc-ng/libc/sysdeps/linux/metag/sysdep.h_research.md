# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/sysdep.h

## Purpose

This header defines Meta assembly syscall wrapper conventions for uClibc, including pseudo-entry generation, syscall traps, return handling, and PIC/non-PIC errno paths.

## Important APIs and Data Structures

Important macros include `PLTJMP`, `ENTRY`, `PSEUDO`, `PSEUDO_END`, `PSEUDO_NOERRNO`, `PSEUDO_ERRVAL`, `DO_CALL`, `ret`, `ret_NOERRNO`, `ret_ERRVAL`, `and SYSCALL_ERROR_HANDLER. The macro layer targets Meta registers such as D1RtP`, `D0Re0`, `and A0StP`.

## Control Flow

Assembly syscall stubs include this header, expand a `PSEUDO*` macro to emit a global entry, load the syscall number, issue `SWITCH #0x440001`, compare the result to the errno range, and either return or run the configured error handler.

## Dependencies

It depends on `common/sysdep.h`, `<features.h>`, `and <libc-internal.h>`, `with assembler-only behavior guarded by __ASSEMBLER__`.

## Integration Points

Every Meta assembly syscall wrapper that uses uClibc's pseudo macros integrates through this file. It also coordinates with `__errno_location`, `errno`, and the shared-library PLT model.

## Risks

The largest risk is ABI drift: trap immediates, register names, and stack adjustments must match the kernel and compiler. The PIC errno path has explicit stack/register saves; a wrong save set can break reentrant errno or return addresses.

## Test/Build Signals

Build signals are successful assembly of Meta syscall stubs in PIC and non-PIC configurations. Runtime signals are syscall wrappers returning positive values unchanged and mapping kernel errno values to `-1` plus `errno`.
