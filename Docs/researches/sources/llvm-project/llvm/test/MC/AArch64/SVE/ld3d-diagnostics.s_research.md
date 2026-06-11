# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld3d-diagnostics.s`
Negative `ld3d` coverage. The same three-register-list rules apply, but scalar+scalar addressing requires `lsl #3`; this file is mainly about parser rejection paths and stable diagnostic text.
