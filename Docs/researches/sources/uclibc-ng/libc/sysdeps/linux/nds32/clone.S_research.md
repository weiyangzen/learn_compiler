# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/clone.S

## Purpose
Implements NDS32 `clone`, including child-stack setup and child function dispatch.

## Important APIs/Data Structures
The important surface includes macros/constants `_ERRNO_H`; entry points or functions `__clone`; weak aliases `__clone, clone`.

## Control Flow
The routine validates `fn` and `child_stack`, aligns the child stack, stores the user function and argument on it, maps libc arguments to the kernel clone ABI, and issues `clone`. The parent returns the pid; the child pops `fn` and `arg`, calls the function, and tail-jumps to `_exit` with its result.

## Dependencies
direct includes `<sysdep.h>`, `<bits/errno.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__clone`, `clone`, `__clone`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
ABI variants (`__NDS32_ABI_2FP_PLUS__`, PIC, and stack-passed extra args) alter offsets. Any mismatch can pass wrong tid/tls arguments or corrupt the child stack.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
