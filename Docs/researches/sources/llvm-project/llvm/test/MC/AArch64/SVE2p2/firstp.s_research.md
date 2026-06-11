# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/firstp.s`
Positive encoding coverage for `firstp xD, pN, pM.{b|h|s|d}` across all element suffixes. Important visible symbols are the scalar `x` destination and unsuffixed first predicate operand; integration-wise it protects a non-vector SVE2p2 instruction path inside the MC layer.
