# Research: sources/llvm-project/llvm/test/MC/RISCV/long-conditional-jump.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/long-conditional-jump.s`
Tests expansion of out-of-range conditional branches into inverted-branch-plus-`jal` sequences, with variants for `+c` and `+relax`. The `.fill` padding makes label distances deterministic, and the checks verify both concrete addresses and relocation behavior under relaxation; the risk is high sensitivity to instruction sizing and compression.
