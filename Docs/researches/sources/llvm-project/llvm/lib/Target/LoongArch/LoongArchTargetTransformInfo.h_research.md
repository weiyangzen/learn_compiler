# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchTargetTransformInfo.h`
Purpose: declares `LoongArchTTIImpl`, the target-specific `BasicTTIImplBase` subclass.
Important symbols/configuration: internal enum of register classes (`GPRRC`, `FPRRC`, `VRRC`); stores `ST` and `TLI`; overrides key TTI hooks and explicitly returns invalid cost for `getPartialReductionCost`.
Dependencies: `LoongArchSubtarget`, `LoongArchTargetMachine`, LLVM analysis/cost-model infrastructure.
Integration role: adapter between generic optimizer queries and LoongArch-specific cost/capability answers.
Risks: returning invalid partial-reduction cost delegates behavior to callers/defaults; that can affect vector reduction planning.
Study notes: read together with the `.cpp`; the header shows exactly which TTI hooks the backend chose to specialize.
