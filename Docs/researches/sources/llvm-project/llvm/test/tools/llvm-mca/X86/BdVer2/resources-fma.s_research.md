# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-fma.s`
- Purpose: exhaustive BdVer2 regression suite for FMA3 instructions, covering `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, plus add-sub variants, across scalar/XMM/YMM and register/memory forms.
- Important symbols/configuration: all cases share the same `RUN` setup; register XMM forms are 1 uOp, YMM forms 2 uOps, memory forms add 5 cycles of latency and AGU/load pressure. The enormous `CHECK` matrix locks down output for mnemonic spelling, arity, and scheduling.
- Dependencies/integration role: acts as a comprehensive target-model baseline for fused FP multiply-add/subtract scheduling on BdVer2.
- Risks: extremely broad coverage means any formatting or itinerary change creates large churn. Because many mnemonics intentionally collapse to identical costs, accidental divergence or unintended deduplication would both be caught here.
- Study notes: pressure is dominated by `PdFPFMA` and `PdFPU0-3`, with memory forms adding `PdAGLU01` and `PdLoad`. Scalar and packed forms are modeled uniformly by family; width mainly changes uOp count, not throughput.
