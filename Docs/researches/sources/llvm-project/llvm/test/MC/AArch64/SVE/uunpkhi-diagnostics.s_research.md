# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uunpkhi-diagnostics.s`
Negative test for `uunpkhi` width legality and MOVPRFX hazards. It enforces the unpack-high widening chain (`b->h`, `h->s`, `s->d`) and uses exact unpredictability diagnostics after both predicated and unpredicated `movprfx`.
