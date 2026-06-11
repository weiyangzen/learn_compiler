# Research: sources/llvm-project/llvm/test/MC/Mips/cnmipsp/invalid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cnmipsp/invalid.s`
Purpose: negative parser test for Octeon+ `saa` and `saad`. Important symbols/configuration: too-few-operands and extra-token cases must be rejected cleanly. Integration role: minimal syntax coverage for the plus-variant instruction set; risk is overly permissive parsing.
