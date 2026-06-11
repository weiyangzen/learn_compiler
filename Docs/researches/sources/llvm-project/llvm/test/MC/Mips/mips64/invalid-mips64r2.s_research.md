# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/invalid-mips64r2.s`
Purpose: large negative suite for instructions added after base `mips64`, plus operand-range validation for `dins*`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64`; checks both feature-gating errors (`dext*`, `drotr*`, `seb`, `wsbh`, `pause`, `mfhc1`, `mthc1`, `di/ei`) and “invalid operand for instruction” for bad `dins/dinsm/dinsu` immediates.
Dependencies/integration: exercises decoder feature bits and semantic operand validators.
Risks: mixed concerns in one file can obscure regressions: a parser change could satisfy one class and still miss another.
Study notes: the `dins*` range cases show assembler-side semantic checks even when the instruction itself is unavailable for the selected CPU.
