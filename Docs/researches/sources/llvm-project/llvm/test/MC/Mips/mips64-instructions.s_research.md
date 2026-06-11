# Research: sources/llvm-project/llvm/test/MC/Mips/mips64-instructions.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64-instructions.s`
Purpose: minimal smoke test for two indexed FP load/store instructions.
Important symbols/configuration: `llvm-mc ... -mcpu=mips64r2`; checks `ldxc1` and `sdxc1` exact encodings.
Dependencies/integration: validates instruction-table coverage for FP indexed memory ops and register-name aliases (`$a0`, `$t9`).
Risks: narrow coverage; only one encoding each, no negative cases.
Study notes: useful as the simplest “is this opcode wired up at all?” test.
