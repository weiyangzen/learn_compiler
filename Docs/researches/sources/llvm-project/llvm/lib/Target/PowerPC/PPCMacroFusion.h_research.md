# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.h

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.h`
- Purpose: declares the PowerPC macro-fusion DAG mutation factory.
- Important symbols:
  - `createPowerPCMacroFusionDAGMutation()`.
- Dependencies:
  - Only `MachineScheduler.h`.
- Integration role: target machine adds this mutation to the machine scheduler to activate the fusion rules implemented in `.cpp`.
- Risks:
  - Minimal; behavior is entirely elsewhere.
- Study notes:
  - File comment explicitly documents the required target-machine hookup.
