# Research: sources/llvm-project/llvm/test/MC/Mips/cplocal-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cplocal-bad.s`
Purpose: negative coverage for `.cplocal`. Important symbols/configuration: O32 must reject the directive entirely, while N32/N64 accept the directive class but still validate register operands and syntax. Integration role: ABI gatekeeping test; risk is exposing N32/N64-only behavior to O32.
