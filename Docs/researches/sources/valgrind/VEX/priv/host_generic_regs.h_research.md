# Research: sources/valgrind/VEX/priv/host_generic_regs.h

## Purpose

This header defines VEX's target-independent host-register model and the public contracts used by backend instruction selection and register allocation. It covers packed register representation, real-register universes, register-use summaries, virtual-to-real remaps, target-opaque instruction arrays, C-call return locations, and the `RegAllocControl` callback table.

## Important APIs/Data Structures

`HReg` is a 32-bit packed register descriptor. Its layout stores virtual flag, register class, hardware encoding, and zero-based index. Inline helpers include `mkHReg`, `hregClass`, `hregIndex`, `hregEncoding`, `hregIsVirtual`, `sameHReg`, and `hregIsInvalid`.

`HRegClass` enumerates supported classes: `HRcInt32`, `HRcInt64`, `HRcFlt32`, `HRcFlt64`, `HRcVec64`, and `HRcVec128`. The comments document spill size expectations that register allocators must mirror.

`RRegUniverse` describes real registers for one host: total size, allocable prefix size, register array, and class-contiguous allocable ranges. `RRegSet` is a 64-bit bitset interpreted in a universe.

`HRegUsage` records real register reads/writes by bitmask and up to five virtual register uses by array. `HRegRemap` maps up to six virtual registers to real replacements. `HInstrArray` stores target-opaque instructions and tracks `n_vregs`.

`RetLoc` describes C-call return locations. `RegAllocControl` is the allocator/backend interface, containing register universe, usage/mapping callbacks, spill/reload/move generation callbacks, optional direct reload support, guest state size, printers, and mode flag.

## Control Flow

The header's executable logic is inline accessor and constructor code. `mkHReg` asserts field bounds and requires virtual registers to have hardware encoding zero. `hregClass` asserts the class is a valid concrete class. `initHRegUsage`, `initHRegRemap`, and `addHInstr` provide small fast paths for common initialization and instruction-array append.

`mk_RetLoc_simple`, `mk_RetLoc_spRel`, `is_sane_RetLoc`, `mk_RetLoc_INVALID`, and `is_RetLoc_INVALID` validate and construct return-location descriptors.

## Dependencies

The header includes `libvex_basictypes.h` and `main_util.h`. It relies on VEX basic scalar types, `Bool`, `UInt`, `ULong`, `Short`, `vassert`, `LIKELY`, and `toBool`. Implementation symbols are provided by `host_generic_regs.c`, `host_generic_reg_alloc2.c`, and `host_generic_reg_alloc3.c`.

## Integration Points

Every target backend that participates in generic register allocation uses this header. Instruction selectors create virtual and real `HReg` values, populate `HInstrArray`, and supply `RegAllocControl` callbacks. The allocator calls back into target code through this contract while using the generic register universe and usage/remap data structures.

The spill-size comments are an important integration point with generated spill/reload instructions and the stack spill area. Any new register class requires coordinated updates to the allocator and universe construction.

## Risks

The packed `HReg` encoding imposes hard bounds: index is 20 bits, encoding is 7 bits, class is 4 bits, and valid classes must stay below 15. Real-register sets assume no more than 64 real registers. The fixed capacities of `HRegUsage` and `HRegRemap` rely on backend instruction forms staying small.

Changing `HRegClass` without updating allocator spill sizing, `RRegUniverse` class ranges, and printing can break allocation. Misordered or non-contiguous allocable class ranges in a backend universe can cause allocators to search the wrong registers.

## Test/Build Signals

Build coverage should include all backends that include this header, because it is a central ABI and data-layout contract. Tests should cover register construction/accessors, invalid assertions in debug builds, universe sanity checks, remap lookup behavior, instruction-array growth, and return-location sanity.
