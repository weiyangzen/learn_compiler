# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.cpp

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetMachine.cpp`
Purpose: registers the LoongArch target, defines target-machine construction defaults, caches per-function subtargets, and configures the pass pipeline.
Important symbols/configuration: hidden toggles for dead-def elimination, loop prefetch, merge-base-offset, sink-fold; code model helper permits only small/medium on all targets and large only on LA64; `LoongArchPassConfig` inserts target-specific passes at IR, machine SSA, pre-regalloc, and pre-emit stages.
Dependencies: `LoongArchMachineFunctionInfo`, TTI, target info registration, atomic expand, branch relaxation, pseudo expansion, DAG ISel.
Integration role: this file is the backend orchestration layer: it creates subtargets, machine-function info, and the ordered pass sequence including `LoongArchOptWInstrsPass` and `LoongArchMergeBaseOffsetOptPass`.
Risks: subtarget cache key is `CPU + TuneCPU + FS`, so ABI comes from module/options rather than the key. Pass ordering matters a lot; moving merge/expand/W-opt passes would change legality assumptions.
Study notes: use this file to locate where each optimization or pseudo-expansion pass runs relative to regalloc and emission.
