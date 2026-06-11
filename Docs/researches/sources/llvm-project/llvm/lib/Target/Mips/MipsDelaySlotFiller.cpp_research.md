# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsDelaySlotFiller.cpp

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsDelaySlotFiller.cpp`
- Purpose: `MipsDelaySlotFiller` is a post-regalloc `MachineFunctionPass` that fills MIPS branch/call delay slots, preferring useful instructions over `NOP`, and invalidates liveness after any reordering. Search order is mainly backward, then successor-BB cloning for terminators, then forward for calls; if filling fails it may switch to compact/no-delay-slot branches or insert/bundle a `NOP`.
- Important symbols/config: `BranchInformation` models branch/else/target facts for hazard checks; `RegDefsUses` and `InspectMemInstr` (`NoMemInstr`, `LoadFromStackOrConst`, `MemDefsUses`) implement register/memory safety filtering; hidden flags gate the pass and each search direction; external `MipsCompactBranchPolicy` influences compact-branch replacement; `isR5900ShortLoopBranch()` adds an erratum-driven “leave as NOP” path.
- Dependencies/integration/risks: tightly coupled to `MipsInstrInfo`/`MipsSubtarget` for compact forms, load-delay-slot safety, and microMIPS call shortening; requires `MachineBranchProbabilityInfoWrapperPass` for successor choice. Main risks are conservative-but-complex hazard logic, CFG-crossing filler cloning plus live-in repair, MIPS1 extra load-delay checks against both branch target and fallthrough, and target-specific exclusions (`MFLO/MFHI`, microMIPS `LWP/SWP/MOVEP`, short-loop R5900 cases).
