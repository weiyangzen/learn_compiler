# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/clone.S

## Purpose

Implements Xtensa `clone`, including parent return and child-thread startup trampoline behavior.

## Important APIs/Data Structures

Exports `__clone` and weak-aliases it to `clone`. Inputs are `fn`, `child_stack`, `flags`, `arg`, `ptid`, `tls`, and `ctid` in Xtensa registers/stack. It uses `SYS_ify(clone)`, `SYSCALL_ERROR_LABEL`, and `_exit`.

## Control Flow

The stub validates non-null function and child stack, rearranges arguments into Linux syscall registers, invokes `clone`, returns the child pid in the parent, and in the child calls the user function with its argument then calls `_exit` with the function result.

## Dependencies

Depends on `<features.h>`, `sysdep.h`, `<bits/errno.h>`, the Xtensa ABI, and the Linux clone syscall convention.

## Integration Points

Integrated with pthread/thread creation, process primitives, and higher-level libc wrappers requiring clone semantics.

## Risks

Stack and register handling are fragile. Null checks must set `EINVAL`, child return must not run parent cleanup code, and FDPIC function descriptors must be loaded correctly on call0 FDPIC builds.

## Test/Build Signals

Build signals are assembly for both Xtensa ABIs and link resolution for `clone`. Runtime tests should cover invalid arguments, parent pid returns, child function execution, and exit status propagation.
