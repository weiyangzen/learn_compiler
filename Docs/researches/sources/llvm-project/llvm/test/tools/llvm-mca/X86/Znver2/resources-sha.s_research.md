# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sha.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sha.s`
- Purpose: tests Intel SHA extension instructions on Znver2: `sha1msg1`, `sha1msg2`, `sha1nexte`, `sha1rnds4`, `sha256msg1`, `sha256msg2`, and `sha256rnds2`.
- Important symbols/config: includes register and memory-source variants, plus immediate `$3` for `sha1rnds4`; `sha256rnds2` check shows the canonical operand form `%xmm0, %xmm0, %xmm2`.
- Dependencies/integration: validates crypto-vector scheduling/resource mappings and load-folding behavior in the X86 backend as surfaced by `llvm-mca`.
- Notable visible behavior: most ops use `Zn2FPU1`/`Zn2FPU2`, memory forms add AGU pressure; `sha1nexte` and `sha1rnds4` are slower throughput `1.00`; `sha256msg2` is modeled with `100` latency and no resource pressure.
- Risks/study notes: mixed realistic and opaque entries in one file make it a good indicator of incomplete model coverage; `sha256msg2` is the standout placeholder case.
