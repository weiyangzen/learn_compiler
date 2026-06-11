# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetMachine.cpp`
- Purpose: registers the MIPS target backend, owns subtarget selection/caching, and defines the pass pipeline.
- Important symbols/config: `LLVMInitializeMipsTarget()` registers four endian/bitness targets plus many passes; constructor creates default, forced-no-MIPS16, and forced-MIPS16 subtargets; `getSubtargetImpl(const Function&)` derives per-function CPU/feature strings from attributes and caches `MipsSubtarget` instances.
- Dependencies/integration: ties together `MipsSubtarget`, object file lowering, DAG selectors, GlobalISel passes, atomic expansion, PIC call optimization, branch expansion, delay slot filling, and constant islands through `MipsPassConfig`.
- Risks/study notes: feature-string rewriting for function attributes is central and easy to miss; pass ordering comments matter, especially around delay slots, branch expansion, long branches, and pre-regalloc flag setting.
