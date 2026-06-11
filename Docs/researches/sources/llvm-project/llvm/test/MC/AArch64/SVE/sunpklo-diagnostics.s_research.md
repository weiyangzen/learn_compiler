# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpklo-diagnostics.s`
Negative counterpart for `sunpklo`, again checking only invalid width ladders and `movprfx` hazards. Purpose and dependencies mirror `sunpkhi-diagnostics.s`; the study distinction is low-half rather than high-half unpack semantics.
