# Research: sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.h

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEFrameLowering.h`
Purpose: declaration of VE frame-lowering behavior and fixed spill-slot layout.

Important symbols/configuration:
- Declares prologue/epilogue emission, call-frame elimination, `hasBP`, `hasGOT`, reserved call frame policy, callee-save determination, and frame-index reference resolution.
- `hasReservedCallFrame()` always returns `true`.
- `getCalleeSavedSpillSlots` hardcodes ABI spill offsets for `SX17..SX33`.
- Private helpers: `isLeafProc`, `emitSPAdjustment`, `emitSPExtend`.

Dependencies/integration:
- Exposes frame-lowering services to generic LLVM codegen and VE backend components.

Risks/study notes:
- Spill-slot offsets are ABI-sensitive constants; any stack-layout change must remain consistent with `.cpp` comments and save/restore code.
- The reserved call frame policy explains why call-frame pseudo handling is mostly a no-op.
