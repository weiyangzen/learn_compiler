# Research: sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc-data.py

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/aix-overflow-toc-data.py`
Generates an LLVM IR stress test with 8195 `toc-data` globals and stores to each, targeting AIX XCOFF TOC-data addressing overflow boundaries. Key configuration is `attributes #0 = { "toc-data" }`; integration is via `llc` assembly checks and `llvm-objdump` relocation checks around the 32 KB signed-offset wrap point. Risk is mainly off-by-one sensitivity in entry counts and relocation index expectations.
