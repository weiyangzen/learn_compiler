# Research: sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc.py`
Similar generator, but for normal TOC entries rather than `toc-data`, using 12290 globals to cross 32-bit and 64-bit TOC offset cutovers. Important visible configuration is `-data-sections=false`, and the checks distinguish `lwz` vs `ld` plus secondary `-65536` / `-131072` offset folding in assembly. Study note: the file intentionally omits the 64-bit objdump test because XCOFF64 dump support was incomplete.
