# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshl-diagnostics.s

Source group: `group-006739-593e5c7acae2`
Grouped report: `Docs/researches/groups/group-006739-593e5c7acae2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/uqshl-diagnostics.s`
Purpose: dense diagnostics for `uqshl`, covering both variable-shift and immediate-shift forms. It validates immediate ranges by lane width, destination/source aliasing, width matching, restricted `/m` predicates, and both vector-shift and immediate-shift error paths.
