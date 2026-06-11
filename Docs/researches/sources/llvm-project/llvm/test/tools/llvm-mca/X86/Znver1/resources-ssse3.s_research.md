# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-ssse3.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-ssse3.s`
- Purpose: Znver1 regression test for SSSE3 packed integer instructions across both MMX and XMM forms, including absolute value, align, horizontal add/sub, multiply-add, shuffle-byte, and sign operations.
- Important configuration: standard `llvm-mca` + `FileCheck` setup; the dual MMX/XMM coverage is the main structural feature of this file.
- Notable visible behavior: many simple sign/abs ops are 1 uOp with 0.33 throughput; `phadd*`/`phsub*` have higher latency and blank pressure attribution like other special horizontal ops; `pmaddubsw` and `pmulhrsw` route through FPU0 according to the resource table; `pshufb` is modeled as a shuffle-class 1-uOp op with load penalties on memory forms.
- Dependencies/integration role: protects the Znver1 model for SSSE3 integer SIMD, especially where MMX and XMM variants should stay numerically aligned in the scheduler data.
- Risks/study notes: MMX and XMM rows look similar but should not be assumed interchangeable outside what is explicitly shown; horizontal ops again appear specially modeled, so updates here may require careful interpretation of blank resource rows.
