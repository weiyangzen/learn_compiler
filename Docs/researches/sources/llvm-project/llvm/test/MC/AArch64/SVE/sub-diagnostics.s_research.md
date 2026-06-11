# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sub-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sub-diagnostics.s`
Large negative coverage for SVE `sub`, spanning invalid register/class/width combinations, predication suffix rules (`/m` or `/z` only), restricted predicates, tied destination/source in predicated forms, immediate domains (`.b` only unshifted `[0,255]`; wider types allow `#imm` or `#imm, lsl #8` up to `65280`), and `movprfx` hazards. This file is a strong study reference for how LLVM’s MC layer splits vector-vector, predicated, and immediate forms into distinct validation paths.
