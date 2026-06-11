# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq1-diagnostics.s`
Small negative test for `zipq1` element-width checking under `+sve2p1`. It only covers mismatched suffix combinations (`h` with `s`, `d` with `s`), so its role is narrow but important for semantic validation before encoding selection.
