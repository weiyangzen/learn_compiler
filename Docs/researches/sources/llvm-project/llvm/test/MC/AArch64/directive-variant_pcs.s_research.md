# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-variant_pcs.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-variant_pcs.s`
Purpose: tests `.variant_pcs` marking of defined and undefined ELF symbols. Important symbols are `local`, `def1`, `def2`, `undef`, and alias `alias_def1`; integration is symbol table flagging (`[VARIANT_PCS]`), with risk that aliases inherit flags incorrectly or directive order with binding affects results.
