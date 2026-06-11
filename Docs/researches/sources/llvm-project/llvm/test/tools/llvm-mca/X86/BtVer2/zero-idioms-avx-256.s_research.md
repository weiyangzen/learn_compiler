# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/zero-idioms-avx-256.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/zero-idioms-avx-256.s`
- Purpose: tests BtVer2 handling of AVX 256-bit “zero idiom” patterns and near-zero idioms across five labeled code regions.
- Important configuration: uses named regions `ZERO-IDIOM-1` through `ZERO-IDIOM-5`, runs with `-timeline -timeline-max-iterations=3`, and checks long-run steady-state stats (`Iterations: 100`).
- Key symbols/data: `vxorps/vxorpd %ymmN,%ymmN,%ymmN` and `vandnps %ymm2,%ymm2,%ymm3` are the focus; the file expects zero-idiom-like latency `1` and fast throughput, but still `2` uOps for the YMM XOR cases.
- Dependencies/integration: depends on correct recognition of named regions and on the BtVer2 vector resource model (`JFPA/JFPM/JFPU0/JFPU1`).
- Risks/study notes: the in-file `TODO` says YMM XOR zero idioms are still mis-modeled, currently consuming `2cy` of `JFPU1` instead of `1cy`; regions 3 and 4 being identical likely serve as duplication/regression coverage for region labeling or iteration handling; region 5 checks lane-permute dependency behavior via `vperm2f128`.
