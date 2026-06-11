# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-negative.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/streaming-mode-neon-negative.s`
Negative streaming-mode test ensuring ordinary Neon-only operations stay illegal when Neon is disabled under SME. It covers scalar/vector examples (`fabd`, `bfcvtn`) and indexed lane extraction instructions (`smov`/`umov`) with non-zero indices, all expected to fail with Neon-related diagnostics. Study note: despite the comments about streaming-mode restrictions, the observable contract here is purely feature gating through `-mattr=+sme,-neon`.
