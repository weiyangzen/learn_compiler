# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse41.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse41.s`
- Purpose: regression test for Zen 1 modeling of SSE4.1 blends, dot products, extraction/insertion, text/byte extensions, min/max, packed multiply, test/round, and non-temporal aligned load.
- Important configuration: same `llvm-mca` command; checks expose implicit operand canonicalization for mask-blend ops (`blendvpd`, `blendvps`, `pblendvb` show implicit `%xmm0` mask in the expected assembly).
- Notable visible behavior: several complex ops are assigned synthetic `100` latency (`dppd`, `dpps`, `mpsadbw`), extraction-to-memory uses 2 uOps and store flags, and `ptest`/`round*` memory forms gain extra uOps versus register forms.
- Dependencies/integration role: covers instruction families introduced in SSE4.1 that are easy to mis-model because they mix shuffle, compare, integer, and scalar FP behavior in one extension set.
- Risks/study notes: canonicalized printed forms can surprise anyone updating the source mnemonics by hand; this file’s checks are sensitive both to opcode lowering text and to scheduler numbers; `movntdqa` appears only as a load form, emphasizing the cache-streaming read model.
