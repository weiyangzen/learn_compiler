# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/directive-arch.s`
Positive directive test showing `.arch armv9-a+sve2p2` is enough to accept `bfcvtnt`. It is minimal but important because it validates inline architecture selection independent of command-line `-mattr`.
