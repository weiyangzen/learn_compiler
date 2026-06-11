# Research: sources/llvm-project/llvm/test/MC/Mips/do_switch1.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/do_switch1.s`
Purpose: regression test for direct-object handling of internal `EK_GPRel64BlockAddress`-style switch table expressions in non-PIC O32-style code. Important symbols/configuration: function `main`, absolute jump table `$JTI0_0` in `.rodata` using `.4byte ($BB0_3)` etc., and comments describing a prior assertion. Integration role: crash-prevention coverage for MC expression lowering around jump tables; risk is assembler assertion or bad relocation folding.
