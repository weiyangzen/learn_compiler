# Research: sources/llvm-project/llvm/test/MC/Mips/do_switch2.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/do_switch2.s`
Purpose: similar switch-table regression, but with abicalls/GOT-based PIC-style O32 code. Important symbols/configuration: `_gp_disp` setup, `%got($JTI0_0)` load, jump table entries emitted with `.gpword`, and branch targets adjusted by `$gp`. Integration role: covers GP-relative block-address expressions in PIC jump tables; risk is failing to lower `.gpword` block addresses or miscomputing the `$gp`-relative target.
