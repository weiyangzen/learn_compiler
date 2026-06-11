# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lbr/mov-add.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/lbr/mov-add.s`
Purpose: latency-mode LBR sampling test on X86. Important bits: snippet file `Inputs/mov_add.att`, `--x86-lbr-sample-period=521`, loop repetition, and expectations for two specific instructions plus `num_repetitions: 10000` and an LBR-derived measurement. Dependencies/integration: exercises the LBR-backed latency measurement mode. Risks/study notes: depends on platform support and special lit feature gating.
