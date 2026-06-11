# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fcvtl-diagnostics.s`
Negative validation for `fcvtl`, focusing on destination list shape and source element width. Important failure modes are “vector register expected” when the operand classes are swapped and “invalid element width” when the scalar source uses `.s` instead of `.h`. Risk is again exact diagnostic-string coupling.
