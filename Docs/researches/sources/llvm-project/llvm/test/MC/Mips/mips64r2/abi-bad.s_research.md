# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r2/abi-bad.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/abi-bad.s`
Purpose: negative ABI/directive test for `.set fp=xx`.
Important symbols/configuration: `not llvm-mc ... -mcpu=mips64r2 -target-abi n64`; exact error says directive requires O32 ABI.
Dependencies/integration: validates assembler directive semantic checks, not opcode handling.
Risks: tied to exact diagnostic text/caret placement.
Study notes: this same pattern repeats for `r3` and `r5`, showing directive policy is ISA-independent.
