# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-pclmul.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-pclmul.s`
Purpose: baseline SSE/CLMUL test for `pclmulqdq` with register and memory sources. Important expected costs match the AVX-512 variants: `1 uOp / 14 cyc / 6.00 RT` for register input and `1 uOp / 20 cyc / 5.67 RT` for memory input, with heavy SBPort0/1/5 pressure. Integration role: keeps non-AVX carry-less multiply aligned with the generic model and gives a direct comparator to `vpclmulqdq` tests. Risk: only one immediate selector is exercised, so encoding coverage is narrow by design.
