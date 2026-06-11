# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udot.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udot.s`
Positive regression for `udot` in full-vector and indexed-lane forms, covering `z0.s, z1.b, z31.b`, `z0.d, z1.h, z31.h`, `z7.b[3]`, and `z15.h[1]`, plus legal unpredicated `movprfx`. It anchors exact encodings for both lane-indexed and full-lane dot-product variants, an area prone to lane-field bugs.
