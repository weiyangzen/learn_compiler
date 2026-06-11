# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z_z.s`
Positive `/z` `frint64z` test with representative `.s` and `.d` encodings and unknown-decoding fallback. Integration-wise it ensures the zeroing variant is printed and decoded distinctly from merge-predicated `frint64z`.
