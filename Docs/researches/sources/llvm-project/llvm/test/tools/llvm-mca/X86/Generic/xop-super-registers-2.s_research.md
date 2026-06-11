# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/xop-super-registers-2.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/xop-super-registers-2.s`
- Purpose: second super-register timeline regression, this time using `vpermil2pd` on `xmm2` inside a `ymm` chain.
- Important configuration: same timeline-focused `llvm-mca` invocation and same style of checks as the previous file.
- Important symbols/patterns: `vpermil2pd $15, %xmm3, %xmm5, %xmm1, %xmm2` is the critical instruction; it has 1-cycle latency and writes `xmm2`, after which `vmulps %ymm2, ...` must respect the `ymm2` super-register dependency.
- Dependencies/integration: validates dependency modeling for mixed-width vector writes across XOP/AVX instructions in the generic scheduler.
- Risks: because the middle instruction is fast, a broken dependency model would noticeably improve the timeline and average wait numbers; this makes the test good at catching accidental “too-optimistic” modeling.
- Study notes: compared with `xop-super-registers-1`, the visible totals are slightly better (`316` vs `318` cycles), matching the shorter latency/resource footprint of `vpermil2pd`.
