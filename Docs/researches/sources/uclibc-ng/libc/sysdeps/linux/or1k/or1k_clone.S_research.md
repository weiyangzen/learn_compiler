# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/or1k_clone.S

## Purpose
Implements the OR1K low-level clone helper used by the C `clone` wrapper.

## Important APIs/Data Structures
The important surface includes macros/constants `CLONE_VM`, `CLONE_THREAD; structures user_desc`, `void; entry points or functions __or1k_clone`.

## Control Flow
It writes `fn`, `arg`, `and flags to the child stack`, `remaps arguments to the kernel clone ABI`, `issues DO_CALL(clone)`, `returns the pid in the parent`, `and in the child loads the saved function and argument`, `calls the function`, `then exits with its return value. Error returns jump to __syscall_error with r3` holding the kernel error.

## Dependencies
direct includes `<sysdep.h>`; the `or1k` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__or1k_clone`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
The child stack layout and `r11 >= 0xfffff001` error test are ABI-sensitive. TLS is read from `r7` directly by the kernel path described in the comments.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
