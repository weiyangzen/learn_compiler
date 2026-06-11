# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-2.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/reg-move-elimination-2.s`
Legacy MMX/SSE move-elimination coverage: `pxor`, `movq`, `xorps`, and a chain of `mov*` forms. The checks show zero resource pressure and zero physical mappings despite many instructions, proving rename-stage elimination works across legacy encodings and move variants.
