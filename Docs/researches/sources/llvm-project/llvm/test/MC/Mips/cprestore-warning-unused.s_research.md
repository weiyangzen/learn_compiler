# Research: sources/llvm-project/llvm/test/MC/Mips/cprestore-warning-unused.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cprestore-warning-unused.s`
Purpose: warns when PIC mode uses a call sequence without any `.cprestore`. Important symbols/configuration: `.cpload $25`, then `jal $25`, and checked warning `no .cprestore used in PIC mode`. Integration role: diagnostics coverage for incomplete GP-management sequences; risk is user-unfriendly silent acceptance.
