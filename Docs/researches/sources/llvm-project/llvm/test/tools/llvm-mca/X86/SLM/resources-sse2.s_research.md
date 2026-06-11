# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse2.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-sse2.s`
- Purpose: extremely broad SLM regression for SSE2 and related MMX/XMM crossover instructions.
- Important configuration: register and memory forms are paired throughout; the file also covers fence/cache ops (`clflush`, `lfence`, `mfence`), streaming stores, scalar/double conversions, packed integer XMM ops, and shuffle/shift families.
- Important symbols/data: the checked table exposes major class boundaries: cheap logical/move ops (`1` uOp), medium-cost converts and packed multiplies, and very expensive FP divide/sqrt (`divpd`, `sqrtpd`, `divsd`, `sqrtsd`). Some 64-bit packed integer ops (`paddq`, `psubq`) are modeled as multi-uop instructions on SLM.
- Dependencies: `llvm-mca` SLM divider/multiplier/FP cluster model, MMX/XMM transfer handling, and X86 canonicalization of compare immediates into `cmpeq*`.
- Integration role: principal regression net for SSE2 scheduling on Silvermont, especially where opcode families split by scalar vs packed and integer vs FP domains.
- Risks/study notes: this file is large enough that it doubles as documentation of SLM’s execution partitioning. Resource checks show which ops are divider-bound, multiplier-bound, or generic FPC/IEC/MEC consumers; that is often more useful than the raw latency numbers.
