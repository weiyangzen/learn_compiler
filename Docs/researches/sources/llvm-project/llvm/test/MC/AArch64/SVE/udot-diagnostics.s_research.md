# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/udot-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/udot-diagnostics.s`
Negative coverage for `udot`, checking valid accumulator/source width pairings (`.s` with `.b`, `.d` with `.h`), restricted register numbers for indexed-lane forms, lane ranges (`[0,3]` for bytes, `[0,1]` for halfwords), and predicated-`movprfx` hazard wording. This file is a strong study reference for indexed vector-lane syntax in SVE dot-product ops.
