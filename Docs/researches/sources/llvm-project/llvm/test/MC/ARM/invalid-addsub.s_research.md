# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-addsub.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-addsub.s`
Purpose: exercises rich multi-note diagnostics for invalid `add`/`sub` forms involving `sp` in Thumb iOS assembly. Important symbols are invalid `add`, `addw`, `sub`, `subw` variants using bad source/destination register combinations or shifts; dependencies are exact diagnostic note sequencing from `llvm-mc`. Integration role is matcher error quality, not just rejection; risk is brittleness because multiple candidate instruction classes contribute notes.
