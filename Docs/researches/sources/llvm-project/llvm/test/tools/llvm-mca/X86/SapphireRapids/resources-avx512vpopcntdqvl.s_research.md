# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpopcntdqvl.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpopcntdqvl.s`
VL version of the AVX-512 VPOPCNTDQ test, spanning XMM/YMM widths, `d/q` element sizes, broadcasts, and mask/zero-mask forms. Integration role is to lock down width-sensitive memory latency (`10` for XMM loads, `11` for YMM loads) while keeping register execution on `SPRPort05`. Study note: behavior is intentionally uniform across `vpopcntd` and `vpopcntq`; only width changes the load side.
