# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpopcntdq.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpopcntdq.s`
Purpose: validates AVX-512 `vpopcntd`/`vpopcntq` ZMM scheduling across register, memory, broadcast, masked, and zero-masked forms. Important expected behavior is uniformity: register forms are `1 uOp / 1 cyc / 0.50 RT`, memory/broadcast forms are `2 uOps / 8 cyc`, and masking does not alter costs or resource pressure. Integration role: locks down popcount-as-vector-op treatment in llvm-mca’s generic X86 model. Risks/study notes: because mask forms are expected to be cost-neutral, this file is sensitive to any future model that charges extra for merge/zero semantics.
