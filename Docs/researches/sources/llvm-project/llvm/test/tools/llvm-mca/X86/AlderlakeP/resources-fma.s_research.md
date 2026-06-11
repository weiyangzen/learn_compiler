# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fma.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-fma.s`
- Purpose/integration: large matrix test for Alder Lake P FMA-family instruction tables, spanning `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*` over packed/scalar and XMM/YMM register plus memory-source forms; nearly all register forms are modeled as 1 uOp, 4-cycle latency, 0.50 throughput, with memory forms adding one load uOp and 11-12 cycle latency.
- Risks/study notes: this is primarily a consistency net across many opcode aliases and operand-order encodings (`132/213/231`), so localized failures often indicate missing schedule aliasing; notable simplification is that many semantically different FMA variants share identical resource footprints, which is intentional here but easy to regress when backend tables are refactored.
