# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/pipe.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/pipe.S` provides the pipe implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<sys/syscall.h>`, `<sys/regdef.h>`, `<asm/pal.h>`.
- Publishes aliases/hidden symbols around `pipe`.
- Uses Linux syscall identifiers/wrappers for `pipe`.
- Assembly labels/entry points include `pipe`, `$syscall_error`.

## Control Flow

The wrapper issues the Alpha `pipe` syscall, branches to libc syscall-error handling on failure, and on success stores the two returned file descriptors into the caller-supplied array before returning zero.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<sys/syscall.h>`, `<sys/regdef.h>`, `<asm/pal.h>; Linux syscall numbers/wrappers for pipe`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
