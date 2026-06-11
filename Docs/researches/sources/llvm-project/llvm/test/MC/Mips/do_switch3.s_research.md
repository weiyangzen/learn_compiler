# Research: sources/llvm-project/llvm/test/MC/Mips/do_switch3.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/do_switch3.s`
Purpose: N64 variant of the switch-table regression. Important symbols/configuration: `%neg(%gp_rel(main))`, `%got_page/%got_ofst` addressing, `.gpdword` jump table entries, and 64-bit arithmetic around block addresses. Integration role: extends the block-address regression to N64-specific relocation forms and wide table entries; risk is incorrect compound relocations or prior assertion paths reappearing only in 64-bit ABI mode.
