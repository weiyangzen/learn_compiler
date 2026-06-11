# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-3.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-3.s`
- Purpose: control variant of the super-register tests where unrelated high-numbered registers (`xmm16`-`xmm20`) are used as extra operands while still redefining `%xmm2/%xmm4/%xmm0`.
- Important configuration: same generic `x86-64` timeline setup and same six-instruction shape as the previous two files.
- Key symbols/data: only the destination registers overlap with the earlier wide defs; the non-overlapping source registers show that the dependency is driven by destination aliasing, not incidental operand reuse.
- Dependencies/integration: guards AVX-512-era extended register naming in addition to subregister tracking.
- Risks/study notes: this is a good study case for separating architectural register-number handling from width overlap logic. Matching metrics with files 1 and 2 imply register index extension does not perturb dependency analysis.
