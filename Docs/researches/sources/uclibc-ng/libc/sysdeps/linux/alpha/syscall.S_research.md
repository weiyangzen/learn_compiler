# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/syscall.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/syscall.S` provides the syscall implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<sys/regdef.h>`, `<asm/pal.h>`.
- Publishes aliases/hidden symbols around `__syscall`.
- Assembly labels/entry points include `__syscall`, `$error`.

## Control Flow

The generic variadic syscall entry moves the requested syscall number and arguments into the architecture syscall registers, executes the kernel trap, and branches through the shared error convention when the kernel reports failure.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<sys/regdef.h>`, `<asm/pal.h>`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
