# Research: sources/valgrind/VEX/priv/host_generic_regs.c

## Purpose

This file implements generic host-register support shared by VEX backends and register allocators. It provides printing, validation, register-usage tracking, register remapping, expandable instruction arrays, and return-location formatting. The code is target-independent and operates on the generic `HReg` and related types declared in `host_generic_regs.h`.

## Important APIs/Data Structures

`ppHRegClass` and `ppHReg` print generic register classes and registers. `RRegUniverse__init` initializes a real-register universe, and `RRegUniverse__check_is_sane` validates its structural invariants.

`ppHRegUsage`, `addHRegUse`, and `HRegUsage__contains` manage instruction register-use summaries. Real registers are tracked by bitmasks; virtual registers are stored in a small array with modes `HRmRead`, `HRmWrite`, or `HRmModify`.

`ppHRegRemap`, `addToHRegRemap`, and `lookupHRegRemap` manage small virtual-to-real register maps. `newHInstrArray`, `addHInstr`, and `addHInstr_SLOW` implement an expandable array of target-opaque `HInstr*`. `ppRetLoc` prints generic C-call return-location descriptors.

## Control Flow

Printing functions are straightforward switches over enum values and call `vpanic` for invalid cases. `RRegUniverse__init` zeroes the structure, sets all register slots to `INVALID_HREG`, and sets allocable class ranges to `N_RREGUNIVERSE_REGS` as the absent-class sentinel.

`RRegUniverse__check_is_sane` validates nonzero bounded size, allocable count, real non-virtual registers with matching indexes, invalid entries after `size`, and contiguous class ranges for allocable registers. It counts registers visited via `allocable_start`/`allocable_end` and asserts that count matches `allocable`.

`addHRegUse` branches on virtual versus real registers. Virtual uses are deduplicated in the small array; conflicting read/write modes merge into `HRmModify`. Real uses set bits in `rRead` and/or `rWritten`.

`addToHRegRemap` rejects duplicate origins, non-virtual origins, virtual replacements, and overfull maps. `lookupHRegRemap` returns real registers unchanged, but requires virtual registers to have an explicit mapping. `addHInstr_SLOW` doubles the instruction array and then delegates back to `addHInstr`.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex.h`, `main_util.h`, and `host_generic_regs.h`. It depends on `LibVEX_Alloc_inline`, `vex_printf`, `vassert`, `vpanic`, `toBool`, and the register types and constants declared in the header.

## Integration Points

Backends use these helpers to construct register universes, describe instruction register usage to the allocator, apply allocator maps, and store selected/generated instructions. Register allocators v2 and v3 depend on `HRegUsage__contains`, `addToHRegRemap`, `lookupHRegRemap`, and `newHInstrArray`.

`RetLoc` printing and constructors support backend handling of conditional C calls, where return locations must sometimes be poisoned when a call is not executed.

## Risks

The real-register set and usage masks assume `N_RREGUNIVERSE_REGS == 64`; `ppHRegUsage` asserts this. If the universe grows, the bitmask representation and scans must change. `N_HREGUSAGE_VREGS` and `N_HREG_REMAP` are fixed small capacities; backends must not report instructions with more operands or remaps than those limits.

Universe validation assumes allocable registers are grouped contiguously by class. If a backend constructs a universe with interleaved classes, allocator searches by class range will be invalid.

## Test/Build Signals

Tests should validate round-trip construction and printing of representative real and virtual `HReg` values, duplicate and modify behavior in `addHRegUse`, failed remap invariants, and universe sanity checking for each backend's register universe. Register allocation tests indirectly exercise most of this file.
