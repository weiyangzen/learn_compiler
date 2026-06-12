# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/clone.S` provides the clone implementation for uClibc-ng on alpha. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<features.h>`, `<bits/errno.h>`, `<sys/syscall.h>`, `<sys/regdef.h>`.
- Defines macros/constants such as `_ERRNO_H`.
- Uses Linux syscall identifiers/wrappers for `clone`.
- Assembly labels/entry points include `clone`, `$error`, `thread_start`.

## Control Flow

The entry validates function and child-stack arguments, stages the function pointer and argument on the child stack, invokes the `clone` syscall, returns directly in the parent, and in the child jumps to the startup label, calls the user function, then exits with that return value.

## Dependencies

This file depends on preprocessor includes `<features.h>`, `<bits/errno.h>`, `<sys/syscall.h>`, `<sys/regdef.h>; Linux syscall numbers/wrappers for clone`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the alpha libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.
- `clone` is sensitive to child stack layout and must preserve the parent/child return distinction from the kernel.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
- Runtime signals include successful thread creation, child function execution, errno on invalid arguments, and clean `_exit` from the child path.
