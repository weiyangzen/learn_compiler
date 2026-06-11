# Research: sources/llvm-project/llvm/test/MC/Mips/branch-pseudos-bad.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/branch-pseudos-bad.s`
Purpose: negative coverage for branch pseudo operand validation and `$at` requirements under `.set noat`. Important symbols/configuration: invalid register/immediate forms for `beql/bne/beq` and a long list of compare-branch pseudos that must fail with `pseudo-instruction requires $at`. Integration role: protects pseudo-expansion safety rules; risk is expanding invalid forms or using `$at` after it was disabled.
