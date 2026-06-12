# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/vfork.S

## Purpose
Implements NDS32 Linux low-level assembly entry points for libc runtime or syscall behavior.

## Important APIs/Data Structures
The important surface includes macros/constants `_ERRNO_H; entry points or functions __vfork; weak aliases __vfork`, `vfork; hidden libc symbols vfork; syscall references vfork`, `fork`.

## Control Flow
Assembly control starts at `__vfork`, `uses the architecture calling convention`, `and returns or branches through libc helper symbols according to the labels in the file. Kernel transitions referenced here include vfork`, `fork`.

## Dependencies
direct includes `<sysdep.h>`, `<bits/errno.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated into libc symbol resolution through `__vfork`, `vfork`, `vfork`, `__vfork`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
NDS32 Linux register allocation, stack alignment, CFI, and PIC handling are hand-coded; assembler acceptance does not guarantee ABI correctness.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
