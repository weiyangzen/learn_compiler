# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st3d-diagnostics.s`
Negative test for triple doubleword stores `st3d`, combining multiples-of-3 VL offsets `[-24,21]`, required `lsl #3` scalar offsets, predicate restrictions, exact three-register contiguous lists, and `movprfx` hazards. Study note: comparing this with `st3b-diagnostics.s` isolates which rules come from vector-count versus element width.
