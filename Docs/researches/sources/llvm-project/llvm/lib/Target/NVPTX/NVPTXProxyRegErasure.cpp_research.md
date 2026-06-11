# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXProxyRegErasure.cpp

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXProxyRegErasure.cpp`
Purpose: removes `ProxyReg*` pseudo-instructions inserted during SelectionDAG lowering to keep `callseq_end` alive, then rewrites uses of proxy outputs back to original registers.

Key symbols/configuration: `NVPTXProxyRegErasure`, `RemoveList`, `RAUWBatch`, handled opcodes `ProxyRegB1/B16/B32/B64`.

Dependencies/integration: machine-function pass run in `addPreRegAlloc()` after parameter forwarding and before later machine cleanups.

Risks: register replacement is use-only and does not revisit defs; correctness relies on `ProxyReg` semantics being pure forwarding. Replacement chaining is flattened one step by checking prior entries.

Study notes: this is a backend-internal cleanup for a SelectionDAG liveness hack, not a user-visible optimization.
