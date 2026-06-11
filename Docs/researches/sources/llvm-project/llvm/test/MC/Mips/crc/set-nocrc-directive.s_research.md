# Research: sources/llvm-project/llvm/test/MC/Mips/crc/set-nocrc-directive.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/crc/set-nocrc-directive.s`
Purpose: checks `.set nocrc` disables CRC instructions even when the target feature is globally enabled. Important symbols/configuration: exact failure is `instruction requires a CPU feature not currently enabled`. Integration role: complements `.set crc` by verifying local feature masking; risk is command-line features overriding per-file toggles.
