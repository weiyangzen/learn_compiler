# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpclmulqdq.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vpclmulqdq.s`
Minimal Sapphire Rapids test for zmm `vpclmulqdq` with immediate operand `$11`, covering register and memory source forms. The important symbols are the immediate, the 1-uOp register form, and the `SPRPort05` execution with added load-port pressure for memory; it guards the vector carry-less multiply scheduler entry. Risk: only one immediate is sampled, so encoding-independent scheduling is assumed rather than exhaustively proven.
