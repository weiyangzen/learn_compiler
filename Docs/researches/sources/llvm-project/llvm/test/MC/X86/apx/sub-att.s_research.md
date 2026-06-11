# Research: sources/llvm-project/llvm/test/MC/X86/apx/sub-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sub-att.s`
- Purpose: broad AT&T-syntax APX test for `sub`, including `{nf}` and non-destructive APX forms.
- Important symbols/config: covers imm8/imm16/imm32, reg-reg, reg-mem, mem-reg, all scalar widths, `{evex}`, `{nf}`, and APX 3-operand forms; rejects `i386` with `ERROR-COUNT-104`.
- Dependencies/integration: `llvm-mc` encoding/printing and APX feature gating; includes relocation-relevant immediate sizes but not symbolic relocations.
- Risks: huge matrix makes omissions easy; correctness depends on EVEX prefix bits, opcode group selection (`0x80/81/83`, `0x28/29/2a/2b`), and no-flags modifier handling.
- Study notes: this is the arithmetic analogue of the shift tests, with `{nf}` toggling flags behavior encoded in EVEX rather than mnemonic changes.
