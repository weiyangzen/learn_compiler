# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact-diagnostics.s`
Negative parser test for `compact`, which uses an unqualified restricted predicate (`p0..p7`, no `/z` or `/m`). It checks width mismatches, invalid predicate decorations/suffixes, restricted-range enforcement, and `movprfx` hazards; the study takeaway is that `compact` has stricter predicate syntax than the `/z` conversion family.
