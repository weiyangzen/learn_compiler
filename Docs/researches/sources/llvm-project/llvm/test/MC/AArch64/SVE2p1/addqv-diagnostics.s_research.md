# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv-diagnostics.s`
Negative diagnostic test for `addqv`, a reduction-to-NEON-vector instruction. It checks restricted predicates `p0..p7` without suffix, destination type restrictions (`v` register only, not `z`), and destination/source element-width matching.

Integration role: SVE2p1 parser validation for reduction instructions with mixed SVE/AdvSIMD register classes. Risk: only invalid forms are tested here; semantics rely on the paired positive file.
