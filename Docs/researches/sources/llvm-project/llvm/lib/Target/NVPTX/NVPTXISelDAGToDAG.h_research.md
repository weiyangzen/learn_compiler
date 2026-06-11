# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.h

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.h`
- Purpose: declaration of the NVPTX DAG selector classes and syncscope mapping helper.
- Important symbols/configuration: `NVPTXScopes`, `NVPTXDAGToDAGISel`, `NVPTXDAGToDAGISelLegacy`, helper APIs like `getAddrSpace`, `getFromTypeWidthForLoad`, `insertMemoryInstructionFence`, `SelectInlineAsmMemoryOperand`.
- Dependencies: NVPTX lowering/register/selection-DAG headers, LLVM `SelectionDAGISel`, inline asm and context types.
- Integration role: exposes the selector interface used by pass creation and tablegen-generated matcher inclusion (`NVPTXGenDAGISel.inc`).
- Risks: stateful members (`Subtarget`, `Scopes`) must be initialized per machine function via `runOnMachineFunction`; selector helpers are numerous and tightly coupled to opcode/tablegen definitions.
- Study notes: the header is the roadmap for the selector’s custom responsibilities: memory ops, intrinsics, addressing, atomics, vector ops, bf16 lowering, and special PTX instructions.
