# Research: sources/newlib-cygwin/libgloss/mips/dvemon.c

## Purpose
Low-level console and memory hooks for the Densan DVE-R3900 board monitor.

## Important APIs/data structures
Exports `outbyte`, `inbyte`, `get_mem_info`, and global `output_debug`. Uses ROM function pointers `ci` and `co` at fixed boot ROM addresses, with 32-bit and 64-bit address variants.

## Control flow
`outbyte` optionally emits control-O before the byte so GDB prints monitor output, then calls the ROM console output function. `inbyte` calls the ROM console input function with blocking wait. `get_mem_info` reports a fixed 16 MiB RAM size.

## Dependencies
Depends on DVE monitor function vectors at `0xbfc00010` and `0xbfc00018`.

## Integration points
Provides libgloss byte I/O and memory sizing for the DVE-R3900 board.

## Risks
Hard-coded ROM addresses make the code board-specific. The fixed memory size ignores board variants. `output_debug` changes console byte stream by adding a prefix for debugger integration.

## Test/build signals
Runtime validation requires monitor ROM functions to be present at the expected addresses and confirms GDB/console output behavior with `output_debug` both enabled and disabled.
