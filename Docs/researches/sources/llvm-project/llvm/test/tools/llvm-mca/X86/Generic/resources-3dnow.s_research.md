# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-3dnow.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-3dnow.s`
- Purpose: instruction-table regression for generic `x86-64` resource modeling of legacy 3DNow!/MMX-family instructions plus `femms`, `prefetch`, and `prefetchw`.
- Important configuration: uses `-instruction-tables`; unlike timeline tests, it validates per-instruction metadata and resource splits only.
- Key symbols/data: paired register and memory forms are listed for most ops (`pfadd`, `pfmul`, `pfrsqrt`, `pmulhrw`, `pswapd`, etc.); `femms` is notable for `31` uOps with side effects, while memory forms consistently add one load uOp and extra latency.
- Dependencies/integration: depends on generic scheduler/resource definitions `SBPort0/1/5/23`; this is effectively a coverage matrix for obscure instruction encodings.
- Risks/study notes: because 3DNow! support is niche, this file is likely to catch accidental coverage gaps. The large `femms` modeling stands out as a special-case microcoded path worth tracing if any backend tables change.
