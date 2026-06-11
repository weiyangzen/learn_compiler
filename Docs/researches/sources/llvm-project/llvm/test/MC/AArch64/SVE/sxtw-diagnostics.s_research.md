# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw-diagnostics.s`
Negative test for predicated sign-extend-word `sxtw`, showing only `.d` is supported and that missing predicate suffixes or `p8` are rejected. This file is tiny but valuable because it nails the narrowest width ladder in the sign-extension family.
