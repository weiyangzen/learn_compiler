# Research: sources/newlib-cygwin/libgloss/mips/idtmon.S

## Purpose
Provides named entry points that jump into fixed slots of the IDT monitor ROM.

## Important APIs/data structures
Exports monitor-backed symbols including `open`, `read`, `write`, `close`, `inbyte`, `outbyte`, `unlink`, `lseek`, `stat`, `mon_printf`, `_flush_cache`, and `get_mem_info`. The `INDIRECT` macro maps each symbol to `0xbfc00000 + index*8`.

## Control flow
Each generated function loads the monitor slot address into `$2` and jumps there, leaving argument and return handling to the monitor ABI.

## Dependencies
Depends on `regs.S`, the IDT monitor slot layout, and non-MIPS16 assembly mode.

## Integration points
Supplies low-level system calls and monitor services for IDT-board libgloss builds.

## Risks
The hard-coded ROM slot table is monitor-version specific. No argument adaptation or error handling exists in these wrappers.

## Test/build signals
Runtime validation requires IDT monitor ROM at the expected base and should exercise console I/O, file-like calls, cache flush, and memory info.
