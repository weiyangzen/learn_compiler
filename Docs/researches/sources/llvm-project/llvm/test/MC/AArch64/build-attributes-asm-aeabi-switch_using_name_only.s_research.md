# Research: sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-switch_using_name_only.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/build-attributes-asm-aeabi-switch_using_name_only.s`
Purpose: checks shorthand subsection switching by name only after an initial full declaration. Important symbols are bare `.aeabi_subsection aeabi_pauthabi` / `aeabi_feature_and_bits`; integration is subsection lookup/reuse, with risk that headerless switches accidentally reset type/optionality or create duplicates.
