# Research: sources/uclibc-ng/libc/sysdeps/linux/nios2/crt1.S

## Purpose
Provides Nios II Linux C runtime startup or constructor/destructor prologue/epilogue assembly for linked programs.

## Important APIs/Data Structures
The important surface includes entry points or functions `_start`, `__data_start`.

## Control Flow
Assembly control starts at `_start`, `__data_start`, uses the architecture calling convention, and returns or branches through libc helper symbols according to the labels in the file.

## Dependencies
direct includes `<features.h>`, `<asm/unistd.h>; the nios2` Linux kernel ABI and compiler predefined macros for that target; uClibc symbol macros such as weak aliases, hidden definitions, or syscall wrapper helpers when referenced.

## Integration Points
Integrated by inclusion from nearby architecture sources or by the architecture object list in the build system.

## Risks
Nios II Linux register allocation, stack alignment, CFI, and PIC handling are hand-coded; assembler acceptance does not guarantee ABI correctness.

## Test/Build Signals
Signals include cross-assembler success, target or QEMU runtime smoke tests for the exported symbol, syscall errno-path tests when relevant, and unwinder checks where CFI is emitted.
