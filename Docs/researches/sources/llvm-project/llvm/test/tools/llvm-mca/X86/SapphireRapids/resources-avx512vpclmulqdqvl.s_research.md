# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpclmulqdqvl.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpclmulqdqvl.s`
VL companion for `vpclmulqdq`, covering XMM and YMM register/memory forms under Sapphire Rapids. It checks that compute stays on `SPRPort05` and that memory forms differ slightly in latency (`10` for XMM, `11` for YMM). Study note: this file mainly verifies width-dependent load latency while keeping execution-port behavior constant.
