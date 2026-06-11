# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx87-sm120a.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx87-sm120a.py`
PTX 8.7 / `sm_120a` wrapper with only llc/ptxas verification and no extra FileCheck prefixes. That suggests the detailed expectations are emitted by `wmma.py` without needing feature-subset gating at this entrypoint.
