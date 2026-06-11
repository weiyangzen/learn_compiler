# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-cpu-negative.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-cpu-negative.s`
Negative `.cpu` feature-toggle test: `generic+sve2p2` followed by `generic+nosve2p2` must reject `fcvtnt`. It ensures CPU-string parsing and feature removal propagate into instruction availability.
