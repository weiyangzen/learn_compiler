# Research: sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx91-sm120f.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/NVPTX/wmma-ptx91-sm120f.py`
PTX 9.1 / `sm_120f` counterpart to the previous file. Its main integration value is cross-checking that `parseGpuArch("120f")` and `has_family_specific_features()` admit the intended late-generation forms.
