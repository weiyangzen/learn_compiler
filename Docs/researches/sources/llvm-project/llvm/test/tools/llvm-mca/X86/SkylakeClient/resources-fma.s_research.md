# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-fma.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-fma.s`
This is the giant FMA-family matrix for Skylake: `vfmadd*`, `vfmsub*`, `vfmaddsub*`, `vfmsubadd*`, `vfnmadd*`, and `vfnmsub*` across PD/PS/SD/SS and XMM/YMM plus memory-source forms. The configuration and dependency pattern is standard, but the file’s value is in pinning the uniform expectation that most register forms are 1 uOp, 4-cycle latency, 0.50 throughput, while memory forms add one load uOp and +5 to +7 latency depending on width/type. Integration role is comprehensive verification of the FMA scheduler tables and operand-order variants, ensuring that mnemonic permutations do not accidentally diverge. Risk is very high maintenance cost: this file is large, repetitive, and backend-wide FMA tuning will regenerate many checks at once.
