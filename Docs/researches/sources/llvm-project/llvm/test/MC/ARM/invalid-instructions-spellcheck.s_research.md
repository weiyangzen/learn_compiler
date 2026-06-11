# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-instructions-spellcheck.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-instructions-spellcheck.s`
Purpose: exercises mnemonic spell-check suggestions for invalid instructions. Important symbols include omitted mnemonic, distant nonsense, close misspellings like `pushh`, `adXd`, `ad`, `ldre`, and `fadd`; checks differ for ARM and Thumb depending on supported candidate sets. Integration role is front-end UX for invalid mnemonic recovery; risk is fragile candidate ordering if the instruction table changes.
