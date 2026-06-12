# Research: sources/valgrind/VEX/priv/host_generic_reg_alloc2.c

## Purpose

This file implements the second version of VEX's target-independent host register allocator. It consumes a `HInstrArray` containing virtual-registerized host instructions and returns a new instruction array with virtual registers mapped to allocatable real registers, inserting spill and reload instructions as needed.

The allocator is target-independent through `RegAllocControl`: target backends supply callbacks to inspect register usage, map registers inside instructions, generate spills/reloads/moves, print instructions/registers, and optionally perform direct reloads from spill slots.

## Important APIs/Data Structures

The exported API is `doRegisterAllocation_v2(HInstrArray* instrs_in, const RegAllocControl* con)`.

`VRegLR` records a virtual register's full live interval, spill offset, spill size, and class. `RRegLR` records hard live ranges for real registers mentioned explicitly by instructions. `RRegState` tracks each allocatable real register's current state: `Free`, `Unavail`, or `Bound`, plus spill-candidate and spill-slot-equivalence flags.

The allocator also maintains `vreg_state`, a reverse map from virtual register number to real-register index or `INVALID_RREG_NO`. `HRegUsage` arrays cache per-instruction register usage. `HRegRemap` is rebuilt per instruction and passed to the backend's `mapRegs` callback.

## Control Flow

Stage 0 initializes output and allocator state. The number of real registers is `con->univ->allocable`; virtual registers are expected to be numbered densely from zero to `instrs_in->n_vregs - 1`.

Stages 1 and 2 scan all input instructions. For every instruction, `con->getRegUsage` fills `HRegUsage`. Virtual-register events build full live ranges and enforce that the first event for a vreg is a write. Real-register mentions build hard live ranges, requiring real-register ranges to begin with writes rather than reads or modifies.

After scanning, real-register live ranges are finalized, copied, and sorted by `live_after` and `dead_before`. Real registers that participate in hard live ranges get `has_hlrs` hints so the allocator can prefer less constrained registers.

Stage 3 allocates stack spill slots from the VEX spill area. Slots are 8 bytes; `HRcFlt64` and `HRcVec128` require two adjacent aligned slots. Offsets are computed as `guest_sizeB * 3 + ss_no * 8`.

Stage 5 is the main allocation loop. It periodically checks invariants, tries vreg-to-vreg move coalescing, frees registers for dead vregs, marks real registers unavailable when hard live ranges begin, handles direct reload optimization, allocates or reloads virtual registers used by the current instruction, spills the most distantly next-used candidate if no free register exists, applies the remap, emits the instruction, and frees real registers when hard live ranges end.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex.h`, `main_util.h`, and `host_generic_regs.h`. It depends heavily on `HReg`, `HRegUsage`, `HRegRemap`, `RRegUniverse`, `RegAllocControl`, `HInstrArray`, `LibVEX_Alloc_inline`, `LibVEX_N_SPILL_BYTES`, `LibVEX_GUEST_STATE_ALIGN`, `vassert`, and `vpanic`.

## Integration Points

Backends integrate through `RegAllocControl`. The allocator expects `getRegUsage` to identify virtual and real register reads/writes accurately; `mapRegs` must rewrite instructions according to a vreg-to-rreg map; `genSpill` and `genReload` must produce valid host instructions for the register class; `directReload` can replace suitable instructions with memory-reading forms.

The allocator also relies on the register universe's class-contiguous allocable ranges. Spill-slot sizing must stay aligned with the `HRegClass` comments in `host_generic_regs.h`.

## Risks

The algorithm uses full live intervals rather than hole-aware live ranges for virtual registers, which can increase spill pressure. It has hard limits: instruction count must be no more than 15000 and vreg count must fit in signed `Short` indexing. `HRegUsage` capacity and `HRegRemap` capacity are small fixed arrays.

Correctness depends on precise `getRegUsage` data. A missed real-register use can let the allocator overwrite a fixed register; a missed virtual-register use can omit reloads or spills. The direct reload path mutates an input instruction and recomputes usage, so backend callbacks must be consistent.

## Test/Build Signals

Useful build signals are successful compilation with all backends that can select `doRegisterAllocation_v2`. Runtime tests should stress helper-call instructions with fixed real-register uses, vreg-vreg moves, direct reload candidates, multiple register classes, high spill pressure, and Flt64/Vec128 spill alignment. Debug builds should pass the periodic allocator `vassert` sanity checks.
