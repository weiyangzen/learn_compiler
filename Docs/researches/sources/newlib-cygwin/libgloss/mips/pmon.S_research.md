# Research: sources/newlib-cygwin/libgloss/mips/pmon.S

## Purpose
Implements low-level entry points into a PMON ROM monitor and exposes libc-style service names through the monitor vector table.

## Important APIs/Data Structures
Exports indirect shims for `read`, `write`, `open`, `close`, `mon_ioctl`, `mon_printf`, `mon_vsprintf`, `mon_ttctl`, `mon_cliexit`, `mon_getenv`, `mon_onintr`, `mon_flush_cache`, `_flush_cache`, and `mon_exception`. Also exports `outbyte`, `get_mem_info`, and for LSI builds `__sizemem`.

## Control Flow
The `INDIRECT` macro loads a function address from `PMON_VECTOR + index * 4` and jumps to it. ABI-specific variants handle EABI differently. `outbyte` calls monitor printing for one character. `get_mem_info` queries monitor memory information and fills the caller's memory structure.

## Dependencies
Includes `regs.S`, uses PMON vector base `0xffffffffbfc00500` or LSI `0xffffffffbfc00200`, and adapts add/sub instructions for 32-bit or 64-bit targets.

## Integration Points
Provides the monitor backend for libgloss system calls and console output when running under PMON firmware.

## Risks
Firmware vector layout must match the selected base and indices. This file forces 32-bit assembly mode outside MIPS16, and ABI differences can affect argument passing.

## Test/Build Signals
Assemble for MIPS32 and MIPS64, inspect vector addresses, and run under PMON to validate file calls, console output, and memory sizing.
