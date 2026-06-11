# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshr-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshr-diagnostics.s`
Negative test for `uqrshr`, targeting three validation axes: vector-list shape, immediate range, and element-width legality. The checked messages show immediate bounds depend on source width and result width, e.g. `[1,16]`, `[1,32]`, `[1,64]`. Integration-wise this protects both immediate decoding rules and SVE list parsing. Study note: the invalid cases make the operand contract clearer than the positive file by exposing alignment requirements for 2-register vs 4-register lists.
