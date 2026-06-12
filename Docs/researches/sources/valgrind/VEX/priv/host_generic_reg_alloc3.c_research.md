# Research: sources/valgrind/VEX/priv/host_generic_reg_alloc3.c

## Purpose

This file implements version 3 of VEX's target-independent host register allocator. Like v2, it maps virtual host registers to real registers and inserts spills/reloads around pressure and fixed-register uses. Compared with v2, it keeps richer per-vreg state, tracks per-real-register hard live ranges directly, and performs prepared vreg-vreg move coalescing before the main allocation pass.

## Important APIs/Data Structures

The exported API is `doRegisterAllocation_v3(HInstrArray* instrs_in, const RegAllocControl* con)`.

`VRegState` combines live range, register class, current disposition, assigned real register, spill offset, and coalescing metadata. Its disposition is `Unallocated`, `Assigned`, or `Spilled`. `RRegState` records whether each real register is `Free`, `Bound`, or `Reserved`, plus the bound vreg and an `eq_spill_slot` optimization flag.

`RRegLR` stores a real-register hard live range. `RRegLRState` owns the dynamic array of live ranges for one real register and points at the current range during allocation. `coalesce_heads` records starts of vreg coalescing chains so spill offsets and effective lifetimes can be propagated.

## Control Flow

Stage 0 initializes vreg, rreg, and real-register-live-range state. It asserts aligned guest state and a nonempty allocable real-register universe. It also limits instruction count to 15000 to keep signed short live-range values safe.

Stage 1 scans all instructions using `con->getRegUsage`. It builds vreg live ranges, rejects first-read and first-modify virtual-register events, records register classes, and builds per-real-register hard live ranges from real register writes followed by reads/modifies.

Stage 2 prepares vreg-vreg move coalescing. If an instruction is a vreg-to-vreg move, the source dies immediately after the move, and the destination starts at the move, the source is marked as coalesced to the destination. Effective dead ranges and coalescing head metadata are updated.

Stage 3 allocates spill slots. Non-coalesced live vregs get slots according to class width and alignment. Coalesced vregs then inherit the spill offset and effective dead range from the head of their coalescing chain.

Stage 4 processes instructions. It periodically validates state, finishes prepared move coalescing by transferring an assigned register or spilled state from source to destination, reserves real registers entering hard live ranges, moves a still-needed vreg away from a reserved register when possible, applies direct reload optimization, allocates/reloads all vregs used by the current instruction, emits the mapped instruction, and frees registers whose hard or virtual live ranges end.

## Dependencies

The file includes `libvex_basictypes.h`, `libvex.h`, `main_util.h`, and `host_generic_regs.h`. It depends on `RegAllocControl` callbacks, `HRegUsage`, `HRegRemap`, `RRegUniverse` class ranges, `LibVEX_Alloc_inline`, `LibVEX_N_SPILL_BYTES`, `LibVEX_GUEST_STATE_ALIGN`, `STATIC_ASSERT`, `vassert`, `vpanic`, and `vex_printf`.

## Integration Points

Backends supply all target-specific behavior through `RegAllocControl`. `genMove` is particularly important in v3 because the allocator may move a vreg from a real register that is about to become reserved into another real register instead of spilling and reloading. `directReload` allows suitable load-from-spill forms on targets that support them.

The allocator expects the `RRegUniverse` allocable ranges to be grouped by register class, because it searches `allocable_start[class]` through `allocable_end[class]`. Spill-slot sizing is coupled to `HRegClass` width assumptions in `host_generic_regs.h`.

## Risks

The coalescing chain logic is more complex than v2. Bugs in `coalescedTo`, `coalescedFirst`, or `effective_dead_before` can cause two live values to share a register or spill slot incorrectly. The `eq_spill_slot` flag avoids redundant stores, but stale truth values would lose modified data; the file tries to clear it on writes and moves.

`find_vreg_to_spill` only scans a bounded number of future instructions, trading optimality for speed. Backend register usage must be exact, especially for fixed real-register mentions, or the `Reserved` state can conflict with generated instruction requirements.

## Test/Build Signals

Build signals include clean compilation for backends using allocator v3 and no static assertion failures for register universe size or spill alignment. Runtime tests should stress vreg-vreg move coalescing chains, hard real-register live ranges such as helper-call argument registers, register pressure requiring spills, direct reloads, and mixed register classes. Debug builds should pass periodic state consistency assertions.
