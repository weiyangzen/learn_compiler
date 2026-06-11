# Research: sources/llvm-project/llvm/test/MC/X86/apx/shrd-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shrd-att.s`
- Purpose: AT&T-syntax APX test for double-width right shift `shrd`.
- Important symbols/config: word/dword/qword, immediate and `%cl` counts, reg/mem destinations, `{evex}`, `{nf}`, and APX 4-operand destination-separate variants; `ERROR-COUNT-48`.
- Dependencies/integration: MC coverage for opcodes `0x2c` and `0xad`.
- Risks: same as `shld`, especially around operand permutation and printer canonicalization.
- Study notes: structurally identical to `shld-att.s` except for opcode family, so differences here are good signals of right-shift-specific bugs.
