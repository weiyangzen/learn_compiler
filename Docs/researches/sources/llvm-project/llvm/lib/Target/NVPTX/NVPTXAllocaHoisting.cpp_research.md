# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAllocaHoisting.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXAllocaHoisting.cpp`
- Purpose: hoists constant-sized `alloca` instructions from non-entry blocks into the entry block.
- Important symbols/config: legacy `FunctionPass` `NVPTXAllocaHoisting`; preserves `StackProtector`; moves each eligible `AllocaInst` before the entry block terminator.
- Dependencies/integration: registered as `"alloca-hoisting"` and exposed through `createAllocaHoisting()`.
- Risks/study notes: only hoists allocas with `ConstantInt` array sizes; dynamic allocas are untouched. The pass assumes entry-block placement is preferable for NVPTX lowering.
