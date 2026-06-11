# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-not-mclass.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-not-mclass.s`
Purpose: ensures ARM M-profile targets reject Thumb instructions not valid on M-class, specifically immediate `blx` and `setend`. Dependencies are `llvm-mc` with `thumbv7m-apple-darwin` and `thumbv6m`, and `FileCheck` against stderr. Risk: intentionally generic diagnostics (`instruction requires: !armv*m`, `invalid instruction`) mean this guards policy more than detailed matcher behavior.
