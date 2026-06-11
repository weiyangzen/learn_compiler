# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfminnm-diagnostics.s`
Negative diagnostic test for `bfminnm`. It mirrors `bfmaxnm-diagnostics.s` with restricted predicate and width validation.

Integration role: keeps NaN-min variant parsing stable. Study note: these concise diagnostics files are mostly about extension-enabled parser tables rather than encoding logic.
