# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/vrgather-vcompress.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/vrgather-vcompress.s`
Purpose: validates X280 scheduling for permutation-heavy RVV ops `vrgather.vv`, `vrgatherei16.vv`, and `vcompress.vm` over the legal `SEW/LMUL` pairs listed in comments.

Important symbols/config: the legal-pair comment is part of the test contract. `FileCheck` asserts large, LMUL-sensitive `RThroughput` and resource occupation on `VLEN512SiFive7VA1`/`VCQ`; `vrgather.vv` and `vrgatherei16.vv` are modeled identically here, while `vcompress.vm` is slightly costlier.

Dependencies/integration: depends on `llvm-mca`, the X280 scheduler description, and assembler support for RVV permutation/compression opcodes. This complements instruction scheduling tables by covering expensive vector-lane rearrangement behavior instead of arithmetic.

Risks/study notes: throughput explodes with LMUL, especially for `e8,m8`, so this file is sensitive to any scheduler formula change. Because only `.vv` and `.vm` encodings are covered, it should not be read as full gather/compress coverage; it is specifically a performance-model regression test.
