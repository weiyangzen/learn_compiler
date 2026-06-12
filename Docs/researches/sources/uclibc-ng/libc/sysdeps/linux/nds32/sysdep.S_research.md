# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/sysdep.S

## Purpose
Implements NDS32 Linux low-level assembly entry points for libc runtime or syscall behavior.

## Important APIs/Data Structures
The important surface includes macros/constants `_ERRNO_H`, `__syscall_error; entry points or functions __syscall_error`.

## Control Flow
Assembly control starts at `__syscall_error`, uses the architecture calling convention, and returns or branches through libc helper symbols according to the labels in the file.

## Dependencies
direct includes `<sysdep.h>`, `<bits/errno.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__syscall_error`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
NDS32 Linux register allocation, stack alignment, CFI, and PIC handling are hand-coded; assembler acceptance does not guarantee ABI correctness.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
