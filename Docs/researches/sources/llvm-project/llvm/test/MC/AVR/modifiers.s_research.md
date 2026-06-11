# Research: sources/llvm-project/llvm/test/MC/AVR/modifiers.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/modifiers.s`
Comprehensive AVR expression-modifier test for `lo8/hi8/hh8/hlo8/hhi8/pm_*` and negated variants, mostly through `ldi`. Important notes are the TODO/FIXME comments, aliasing of `hlo8` to `hh8`, and intentional out-of-bounds constants; this file is about parser/fixup spelling and printed canonical forms more than semantic range validation.
