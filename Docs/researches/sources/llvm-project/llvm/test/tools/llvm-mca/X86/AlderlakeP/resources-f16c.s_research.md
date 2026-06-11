# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-f16c.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-f16c.s`
- Purpose/integration: covers F16C conversion ops `vcvtph2ps` and `vcvtps2ph` for register/load/store variants and XMM/YMM widths; register forms are 2-uOp conversions, memory-source `vcvtph2ps` is faster-throughput than compute-only forms, and store forms add a third uOp plus store-port pressure.
- Risks/study notes: width changes affect latency (`xmm` vs `ymm`) but not resource class, so this file is useful when auditing vector-width-specific scheduling; immediate `$0` is fixed, so it does not probe rounding-control variant handling beyond baseline encoding.
