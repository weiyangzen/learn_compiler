# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-pclmul.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-pclmul.s`
Baseline SSE/XMM carry-less multiply test for `pclmulqdq` register and memory forms with immediate `$11`. It validates the same execution-port story as the AVX-512 versions (`SPRPort05` compute plus load ports for memory), but for the legacy encoding. Integration role is ensuring old and new CLMUL encodings stay consistent where expected.
