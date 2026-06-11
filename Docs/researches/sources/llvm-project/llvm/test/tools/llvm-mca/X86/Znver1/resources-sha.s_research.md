# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sha.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sha.s`
- Purpose: validates Znver1 scheduling for Intel SHA extensions, covering message schedule, round, and next-state instructions.
- Important symbols/configuration: includes `sha1msg1`, `sha1msg2`, `sha1nexte`, `sha1rnds4`, `sha256msg1`, `sha256msg2`, `sha256rnds2`; checks show mixed realistic latencies and one `100`-latency outlier.
- Dependencies/integration role: regression coverage for crypto SIMD instruction decoding and Znver1 FPU-pipe scheduling.
- Risks: `sha256msg2` is modeled with latency `100` and no resource pressure, so the suite mixes concrete and fallback models in one file.
- Study notes: most SHA ops use `ZnFPU1`/`ZnFPU2` plus AGUs for memory forms; `sha1rnds4` and `sha256rnds2` are the costlier concrete entries, while `sha1msg2` is notably cheaper than `sha1msg1`.
