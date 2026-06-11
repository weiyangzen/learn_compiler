# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmopa-diagnostics.s`
Negative parser tests for `bmopa` under `+sme2`. They enforce legal ZA tile range (`za0.s`..`za3.s` implied by diagnostics), correct predicate form (`pN/m`, restricted to `p0..p7`), and matching `.s` element widths on vectors. Integration role is diagnostic stability for boolean/bitwise matrix outer-product accumulation. Risk is that one `CHECK-NEXT` line drops the mnemonic prefix before `za0.s`, so this file is slightly more brittle/readability-poor than most.
