# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp-diagnostics.s`
Negative test for `firstp`, which extracts an index/result into an `x` register from two predicates. It checks invalid predicate forms (`p15` raw, mismatched suffixes) and invalid destination register classes (`sp`, `w0`); this is more about operand typing than feature gating.
