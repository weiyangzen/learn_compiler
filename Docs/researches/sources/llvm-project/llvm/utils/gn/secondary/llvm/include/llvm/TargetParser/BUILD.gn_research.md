# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/TargetParser/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/include/llvm/TargetParser/BUILD.gn`
Purpose: drives TableGen outputs for target-parser headers. Key symbols: tablegen targets for ARM, AArch64, PowerPC, and RISCV definitions, all grouped under `group("gen")`; all use `llvm-min-tblgen`. Integration: public target-parser code depends on these generated `.inc`/definition files rather than hardcoding them in source. Risks/study: coverage is architecture-specific and only as complete as the listed generators; if parser sources start including new generated defs, this file must track them.
