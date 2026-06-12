# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/sigrestorer.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/sigrestorer.S` provides the sigrestorer implementation for uClibc-ng on arc. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<sysdep.h>`.
- Uses Linux syscall identifiers/wrappers for `rt_sigreturn`.
- Assembly labels/entry points include `__default_rt_sa_restorer`.

## Control Flow

Control flow is ABI-shaped assembly: the exported entry arranges fixed registers or trampoline state, invokes the required kernel/runtime convention, and returns or traps according to that ABI contract.

## Dependencies

This file depends on preprocessor includes `<sysdep.h>`; Linux syscall numbers/wrappers for `rt_sigreturn`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the arc libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
