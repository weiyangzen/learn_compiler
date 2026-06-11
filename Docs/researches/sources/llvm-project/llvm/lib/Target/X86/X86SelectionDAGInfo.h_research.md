# Research: sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.h

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SelectionDAGInfo.h`
Purpose: declares X86-specific SelectionDAG target hooks and the X86-specific SDNode opcode range.

Important symbols/configuration: `X86ISD::NodeType` extends the generated opcode set with nodes such as `POP_FROM_X87_REG`, `GlobalBaseReg`, `PCMPISTR`, `PCMPESTR`, `LCMPXCHG16_SAVE_RBX_DAG`, `MGATHER`, `MSCATTER`, and Key Locker nodes. `FIRST_MEMORY_OPCODE`/`LAST_MEMORY_OPCODE` delimit the opcodes that should be treated as target memory operations. `X86SelectionDAGInfo` overrides `getTargetNodeName`, `isTargetMemoryOpcode`, `verifyTargetNode`, `EmitTargetCodeForMemset`, and `EmitTargetCodeForMemcpy`.

Dependencies/integration: includes `SelectionDAGTargetInfo.h` and generated `X86GenSDNodeInfo.inc`. The enum and hooks are the interface consumed by the `.cpp` implementation and the broader X86 SelectionDAG pipeline.

Risks: the manually maintained opcode range and manual-name list must stay synchronized with the implementation. Adding new custom X86ISD nodes requires touching both the enum and the `.cpp` switch/range logic.

Study notes: this header is small but semantically important because it defines which X86-specific DAG nodes exist outside generated `.td` coverage, and which ones participate in memory-opcode handling.
