# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.h

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.h`
- Purpose: declares the `SystemZTargetMachine` specialization over `CodeGenTargetMachineImpl`.
- Important symbols/config: owns `TLOF` and `SubtargetMap`; deletes the parameterless `getSubtargetImpl()` to force per-function subtarget lookup.
- Dependencies/integration: exposes hooks consumed by generic codegen infrastructure: pass config creation, TTI creation, machine-function-info allocation, pre/post-RA scheduling, object-file lowering.
- Risks: mutable per-function subtarget cache means behavior depends on attribute-derived keys staying stable; post-RA scheduling is always enabled via `targetSchedulesPostRAScheduling()`.
- Study notes: this header is the narrow contract; most SystemZ policy lives in the `.cpp`.
