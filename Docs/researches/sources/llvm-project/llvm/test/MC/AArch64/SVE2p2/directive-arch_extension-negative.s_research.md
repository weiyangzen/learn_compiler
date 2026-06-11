# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch_extension-negative.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch_extension-negative.s`
Negative `.arch_extension` test: enable `sve2p2`, disable it with `nosve2p2`, then require failure on `bfcvtnt`. It covers the extension-state toggle path, not opcode semantics.
