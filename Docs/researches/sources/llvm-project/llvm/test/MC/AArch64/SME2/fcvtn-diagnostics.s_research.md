# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtn-diagnostics.s`
Negative tests for `fcvtn` under `+sme2`, structurally parallel to `fcvt-diagnostics.s`. They validate the same 2-vector `.s` list shape and `.h` destination requirement, with one case specifically reporting `invalid element width` for `z0.s` destination. Integration role is to freeze the distinct narrowing-conversion parser behavior. Risk is similar to `fcvt`: nearby instruction families can easily drift in diagnostic wording.
