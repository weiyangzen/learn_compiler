# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sunpkhi-diagnostics.s`
Negative test for `sunpkhi`, focused on invalid width ladders and `movprfx` incompatibility. The only legal visible ladder is source width widening by one step (`b->h`, `h->s`, `s->d`), so the file mainly guards operand typing and post-`movprfx` hazard checks.
