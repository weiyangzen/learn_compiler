# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops-diagnostics.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bmops-diagnostics.s`
Negative counterpart to `bmopa-diagnostics.s` for the subtract form. It validates the same tile range, predicate restrictions, and element-width rules, so its main integration value is ensuring the sibling opcode shares validator behavior and diagnostic text. Risk is duplicated maintenance: any parser wording changes must stay synchronized across both files.
