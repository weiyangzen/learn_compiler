# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-movwt-reloc.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-movwt-reloc.s`
Purpose: verifies `movw`/`movt` with `:lower16:` and `:upper16:` on Thumbv8-M Base emit both preserved assembly syntax and correct relocations. Important symbols are `function`, `external`, and `test`; relocation checks assert `R_ARM_THM_MOVW_ABS_NC` and `R_ARM_THM_MOVT_ABS`. Study note: this is primarily a relocation contract test between `llvm-mc` and `llvm-readobj`, not an encoding range test.
