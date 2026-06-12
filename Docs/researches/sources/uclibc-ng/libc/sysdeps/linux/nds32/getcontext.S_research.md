# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/getcontext.S

## Purpose
Saves an NDS32 synchronous user context into `ucontext_t`.

## Important APIs/Data Structures
The important surface includes entry points or functions `__getcontext`; weak aliases `__getcontext, getcontext`; syscall references `rt_sigprocmask`.

## Control Flow
The function stores link register, preserved general registers, signal mask via `rt_sigprocmask`, and optional FPU state depending on `__NDS32_ABI_2FP_PLUS__` and the FPU register configuration. It returns zero with a first-return indicator on success, or `-1` on mask-save failure.

## Dependencies
direct includes `<sysdep.h>`, `"ucontext_i.h"; the nds32` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__getcontext`, `getcontext`, `__getcontext`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
The offsets from `ucontext_i.h` must match `sys/ucontext.h`; FPU configuration dispatch must not save unsupported registers.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
