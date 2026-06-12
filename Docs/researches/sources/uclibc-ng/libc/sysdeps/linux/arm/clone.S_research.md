# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/clone.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/clone.S` provides the clone implementation for uClibc-ng on arm. The file is assembled into libc or startup/runtime objects where the ABI requires hand-written register, stack, syscall, or entry-sequence handling.

## Important APIs/Data Structures

- Includes: `<sysdep.h>`, `<features.h>`, `<bits/errno.h>`, `<sys/syscall.h>`, `<bits/arm_asm.h>`, `<bits/arm_bx.h>`.
- Defines macros/constants such as `_ERRNO_H`.
- Publishes aliases/hidden symbols around `__clone`.
- Uses Linux syscall identifiers/wrappers for `clone`.
- Assembly labels/entry points include `__clone`, `__einval`, `__error`, `_END`.

## Control Flow

The entry validates function and child-stack arguments, stages the function pointer and argument on the child stack, invokes the `clone` syscall, returns directly in the parent, and in the child jumps to the startup label, calls the user function, then exits with that return value.

## Dependencies

This file depends on preprocessor includes `<sysdep.h>`, `<features.h>`, `<bits/errno.h>`, `<sys/syscall.h>`, `<bits/arm_asm.h>`, `<bits/arm_bx.h>; Linux syscall numbers/wrappers for clone`; architecture assembler syntax, register ABI, and uClibc symbol/hidden-alias macros.

## Integration Points

The object links into the arm libc/startup/sysdeps archive and is selected instead of generic C code where the ABI requires exact registers, stack shape, or entry naming.

## Risks

- Assembly code has little type checking; register naming, stack alignment, global pointer setup, and hidden-symbol calls must match the target ABI exactly.
- `clone` is sensitive to child stack layout and must preserve the parent/child return distinction from the kernel.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Assembler/link tests should verify exported symbol names, hidden aliases, relocation model, and absence of unresolved syscall/error-handler symbols.
- Runtime signals include successful thread creation, child function execution, errno on invalid arguments, and clean `_exit` from the child path.
