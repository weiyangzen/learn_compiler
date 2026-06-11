# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse1.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse1.s`
- Purpose: large SLM regression for SSE1 plus MMX-adjacent instructions, spanning arithmetic, comparisons, conversions, moves, reciprocal/sqrt approximations, fences, prefetches, and mixed MMX/SSE operations.
- Important configuration: `RUN` uses `-mcpu=slm`; almost every opcode is tested in both register and memory forms, exposing the delta added by `SLM_MEC_RSV`.
- Important symbols/data: normal ALU ops are mostly `1` uOp; expensive outliers include `divps`/`sqrtps`/`rcpps` and stateful ops like `ldmxcsr`, `stmxcsr`, `sfence`, `movntq`. Checks also show canonicalization of `cmpps $0`/`cmpss $0` into `cmpeqps`/`cmpeqss`.
- Dependencies: `llvm-mca`, SLM FP divider/multiplier/resource tables, memory engine model, and X86 instruction canonicalization for SSE mnemonics and compare immediates.
- Integration role: this is a cornerstone scheduler regression for first-generation SSE semantics on SLM, especially mixed-domain instructions (`cvtpi2ps`, `cvtps2pi`, `pinsrw`, `pextrw`) and approximate math ops.
- Risks/study notes: because the file mixes SSE, MMX, control-register state ops, fences, and prefetch hints, a single backend refactor can trigger many unrelated-looking diffs. The resource totals are especially informative: divider-heavy ops dominate `SLMFPDivider`, while many shuffles/logicals route through `SLM_FPC_RSV0/1`.
