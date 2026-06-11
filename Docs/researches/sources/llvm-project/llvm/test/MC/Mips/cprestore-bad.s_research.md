# Research: sources/llvm-project/llvm/test/MC/Mips/cprestore-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cprestore-bad.s`
Purpose: negative coverage for `.cprestore`. Important symbols/configuration: unsupported in MIPS16 mode, missing offset and non-absolute expressions are rejected, negative offsets warn as ineffective, and extra operands are rejected. Integration role: validates directive operand semantics before delayed GP-reload insertion; risk is accepting nonsensical save slots.
