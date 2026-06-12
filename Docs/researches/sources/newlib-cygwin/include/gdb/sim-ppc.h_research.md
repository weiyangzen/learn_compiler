# Research: sources/newlib-cygwin/include/gdb/sim-ppc.h

## Purpose
Defines PowerPC simulator register numbering and register-set sizes for GDB. It is the shared register-ID space used by `sim_fetch_register` and `sim_store_register`.

## Important APIs/Data Structures
`enum sim_ppc_regnum` covers 32 general-purpose registers, 32 floating-point registers, 32 Altivec vector registers, SPE upper-half and full 64-bit embedded vector registers, segment registers, and a large contiguous special-purpose register range through SPR1023. Count constants define GPR/FPR/VR/SR/SPR set sizes. `sim_spr_register_name(int)` returns a name for known SPR numbers.

## Control Flow
No local logic exists, aside from the declared SPR-name lookup implemented elsewhere. Consumers calculate enum IDs and call simulator register access functions.

## Dependencies
Only C/C++ linkage guards in this header.

## Integration Points
Used by PowerPC simulator, GDB PPC register caches, Altivec/SPE support, and register display/name code.

## Risks
This is a large ordered enum; any numeric drift breaks many registers. SPR numbers are dense but not all have architectural names, so callers must handle NULL from `sim_spr_register_name`.

## Test/Build Signals
Signals include PPC simulator builds, register fetch/store tests for GPR/FPR/VR/SPE/SR/SPR classes, SPR name lookup tests, and GDB register display checks.
