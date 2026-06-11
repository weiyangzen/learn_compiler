# Research: sources/llvm-project/llvm/test/MC/X86/apx/xor-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-att.s`
- Purpose: broad AT&T-syntax APX test for `xor`, including `{nf}` and 3-operand forms.
- Important symbols/config: same matrix style as `sub-att.s`: immediate widths, reg-reg, reg-mem, mem-reg, all scalar widths, `{evex}`, `{nf}`, APX non-destructive destination forms, and `ERROR-COUNT-104` on `i386`.
- Dependencies/integration: MC encoder/pretty-printer coverage for opcodes `0x80/81/83`, `0x30/31/32/33`.
- Risks: exact opcode-group bytes are the main distinction from `sub`; copy-structure means accidental opcode reuse would be a plausible regression.
- Study notes: because `xor` is common in zeroing idioms, byte-stable encoding choices matter beyond pure correctness.
