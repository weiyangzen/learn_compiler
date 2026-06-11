# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.h`
Purpose: declares NVPTX custom DAG node opcodes and the SelectionDAG target-info subclass.

Key symbols/configuration: `NVPTXISD::NodeType` entries like `SETP_F16X2`, `ATOMIC_CMP_SWAP_B128`, `LoadV2/V4/V8`, `MLoad`, `LDUV2/V4`, `StoreV2/V4/V8`; class `NVPTXSelectionDAGInfo`.

Dependencies/integration: included by subtarget and lowering code; generated opcode boundary comes from `NVPTXGenSDNodeInfo.inc`.

Risks: memory-op range markers `FIRST_MEMORY_OPCODE`/`LAST_MEMORY_OPCODE` need maintenance as nodes are added.

Study notes: the comments around 128-bit atomics show how NVPTX models operations by splitting values into 64-bit halves.
