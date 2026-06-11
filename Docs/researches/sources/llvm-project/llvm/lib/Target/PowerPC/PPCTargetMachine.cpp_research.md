# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetMachine.cpp`
- Purpose: top-level PPC target registration, target-machine construction, subtarget caching, scheduler creation, and pass-pipeline assembly.
- Important symbols/config: defines many hidden `cl::opt` backend toggles; `LLVMInitializePowerPCTarget` registers targets and passes; helper functions compute feature-string additions, ABI, relocation model, code model, and scheduler instances; `PPCPassConfig` injects PPC-specific IR, ISel, MachineSSA, pre-regalloc, and pre-emit passes.
- Dependencies/integration: central integration point tying `PPCSubtarget`, object files, schedulers, DAG/GlobalISel, machine passes, and TTI together; `getSubtargetImpl` caches per-function subtargets keyed by CPU/TuneCPU/feature string plus soft-float.
- Risks/study notes: pipeline order matters a lot here, especially TLS fixup, TOC reg deps, CTR loops, VSX swap removal, and atomic pseudo expansion; `computeFSAdditions` mutates feature strings implicitly, so debugging feature mismatches requires checking both function attributes and these injected defaults.
