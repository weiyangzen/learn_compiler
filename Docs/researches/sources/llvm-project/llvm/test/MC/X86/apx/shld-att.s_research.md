# Research: sources/llvm-project/llvm/test/MC/X86/apx/shld-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shld-att.s`
- Purpose: AT&T-syntax APX test for double-width left shift `shld`.
- Important symbols/config: covers word/dword/qword, immediate and `%cl` counts, register and memory destinations, `{evex}`, `{nf}`, and APX 4-operand non-destructive forms; rejects `i386` with `ERROR-COUNT-48`.
- Dependencies/integration: MC encoder/decoder for opcodes `0x24` and `0xa5` under EVEX/APX rules.
- Risks: operand ordering is subtle because classic `shld` already has three logical operands; APX adds a separate destination, making printer/parser mistakes plausible.
- Study notes: the 4-operand forms are the distinguishing APX feature here; memory forms preserve source register plus count plus explicit destination register.
