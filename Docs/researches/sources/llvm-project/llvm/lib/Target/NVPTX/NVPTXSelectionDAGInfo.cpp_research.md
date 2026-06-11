# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXSelectionDAGInfo.cpp`
Purpose: provides NVPTX-specific SelectionDAG metadata, target-node names, memory-op classification, and custom verification exceptions.

Key symbols/configuration: `NVPTXSelectionDAGInfo`, `getTargetNodeName`, `isTargetMemoryOpcode`, `verifyTargetNode`, generated `NVPTXGenSDNodeInfo`.

Dependencies/integration: owned by `NVPTXSubtarget` and queried during SelectionDAG-based codegen.

Risks: manual switch lists must stay aligned with `NVPTXISD` enum additions. `verifyTargetNode` has a special exemption for `ProxyReg`, which indicates an intentional mismatch with generic verifier expectations.

Study notes: this is infrastructure glue for custom DAG nodes not fully represented in TableGen.
