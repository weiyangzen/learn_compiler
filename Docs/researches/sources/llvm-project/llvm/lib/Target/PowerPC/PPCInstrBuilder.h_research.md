# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrBuilder.h

Source group: `group-006548-219124b8b484`
Grouped report: `Docs/researches/groups/group-006548-219124b8b484_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrBuilder.h`
- Purpose: tiny helper header for constructing PowerPC machine instructions with frame references using `BuildMI`.
- Important symbol: `addFrameReference(const MachineInstrBuilder&, int FI, int Offset = 0, bool mem = true)`.
- Behavior is purely operand-ordering glue: for memory references it emits `imm, frameindex`; otherwise it emits `frameindex, imm`. The file comment states this is to match PPC operand conventions for memory references.
- Dependency surface is minimal: only `llvm/CodeGen/MachineInstrBuilder.h`.
- Integration role: used by backend MI emission code to hide PPC-specific operand ordering when referencing stack slots or abstract frame objects.
- Risk: the `mem` boolean changes operand order, so using the wrong mode will build a structurally valid but semantically wrong instruction.
- Study notes: this is small but important when reading custom inserters or frame-lowering code, because PPC memory operands are not added in the same order as many other targets.
