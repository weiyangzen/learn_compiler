# Research: sources/llvm-project/llvm/test/MC/Mips/cnmips/invalid-wrong-error.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cnmips/invalid-wrong-error.s`
Purpose: regression test that unsupported Octeon COP3 loads/stores produce the correct feature-disabled diagnostic. Important symbols/configuration: `lwc3/swc3/ldc3/sdc3` under `-mcpu=octeon`, with the checked message `instruction requires a CPU feature not currently enabled`. Integration role: diagnostics-only coverage; risk is rejecting correctly but with misleading error text.
