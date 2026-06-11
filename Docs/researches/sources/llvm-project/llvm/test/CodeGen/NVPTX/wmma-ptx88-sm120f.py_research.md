# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120f.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx88-sm120f.py`
PTX 8.8 / `sm_120f` wrapper. Its role is to cover the sibling family-specific feature path for `120f`; risk is that subtle `a` vs `f` gating bugs in `wmma.py` would only appear in these late-version wrappers.
