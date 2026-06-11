# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-aes.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-aes.s`
- Purpose: instruction-table regression for AES-NI instructions and `aeskeygenassist` on generic `x86-64`.
- Important configuration: covers register and memory forms of `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`.
- Key symbols/data: round ops are `2` uOps, latency `7`, throughput `1.00`; memory forms add one load uOp and +6 latency. `aesimc` is slower (`latency 12`, throughput `2.00`), while `aeskeygenassist` is modeled as a single but expensive uOp with very poor throughput (`3.67` / `3.33`).
- Dependencies/integration: depends on the generic AES resource mapping, heavily using `SBPort5` plus load ports for memory operands.
- Risks/study notes: this file is a compact reference for how `llvm-mca` distinguishes AES round transforms, inverse mix-columns, and keygen. The throughput asymmetry of `aeskeygenassist` is the main non-obvious datum.
