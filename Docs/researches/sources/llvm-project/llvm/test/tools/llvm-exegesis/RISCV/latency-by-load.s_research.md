# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-load.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-load.s`
Purpose: latency-mode coverage for loads and special cases on RISC-V. Important bits: normal load opcodes must serialize with `X10` base/dest patterns, `LUI` must report no serial strategy, and `LR_W_RL` requires `+a`. Dependencies/integration: touches both successful snippet synthesis and expected strategy failure behavior. Risks/study notes: heterogeneous checks make it a useful broad regression file.
