# Research: sources/newlib-cygwin/include/gdb/sim-d10v.h

## Purpose
Defines D10V simulator/GDB register numbers and memory-space translation helper declarations. It models both physical segments and logical DMAP/IMAP address spaces.

## Important APIs/Data Structures
Memory constants distinguish unified, instruction, data, DMAP, and IMAP spaces. `sim_d10v_translate_dmap_addr`, `sim_d10v_translate_imap_addr`, and `sim_d10v_translate_addr` translate offsets using regcache callbacks. `enum sim_d10v_regs` covers 16 general registers, 16 control registers, accumulators, stack pointers, IMAP/DMAP registers, and `TS2_DMAP`. Count constants describe group sizes.

## Control Flow
GDB/simulator code calls translation helpers before memory accesses. The helpers return the number of bytes valid for the translated physical mapping and write the physical address to the output pointer.

## Dependencies
No includes; C++ linkage guards are provided.

## Integration Points
Used by D10V simulator memory access, register-cache mapping, and GDB target address interpretation.

## Risks
Logical and physical address prefixes have different meanings for GDB and remote hardware. Ignoring partial translation lengths can make multi-byte memory operations cross invalid mapping boundaries.

## Test/Build Signals
Signals include D10V simulator builds, physical/logical memory tests, DMAP/IMAP boundary tests, and register access tests for general, control, accumulator, and mapping registers.
