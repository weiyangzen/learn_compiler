# Research: sources/newlib-cygwin/include/gdb/sim-cr16.h

## Purpose
Defines CR16 simulator/GDB register numbers and address translation helper declarations for mapped instruction/data memory.

## Important APIs/Data Structures
Memory-space constants describe unified, instruction, data, DMAP, and IMAP regions. Functions `sim_cr16_translate_dmap_addr`, `sim_cr16_translate_imap_addr`, and `sim_cr16_translate_addr` translate virtual offsets using caller-provided register callbacks. `enum sim_cr16_regs` covers general registers, PC, stack pointers, interrupt base, PSR, CFG, DBS/DCR/DSR, and cache/address registers. Count constants describe register groups.

## Control Flow
Callers translate virtual addresses by supplying a regcache pointer and callbacks for DMAP/IMAP registers; the helper returns how many bytes can be addressed contiguously and writes a physical address.

## Dependencies
No includes; it uses function pointers over opaque `void *regcache`.

## Integration Points
Used by CR16 simulator memory access, GDB address translation, and register-cache mapping.

## Risks
Address translation can cross page boundaries, so callers must honor the returned byte count. Incorrect register callbacks produce wrong physical addresses.

## Test/Build Signals
Signals include CR16 simulator builds, DMAP/IMAP translation tests, boundary-crossing memory tests, and register fetch/store mapping checks.
