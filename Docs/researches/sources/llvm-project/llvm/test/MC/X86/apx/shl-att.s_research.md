# Research: sources/llvm-project/llvm/test/MC/X86/apx/shl-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/shl-att.s`
- Purpose: large AT&T-syntax APX test for `shl` encodings, including APX `{nf}` and 3-operand non-destructive forms.
- Important symbols/config: covers imm8 counts, implicit count `1`, `%cl` counts, register-only and memory operands, widths b/w/l/q, `{evex}` destructive forms, `{nf}` flag-suppressed forms, and destination-separate APX forms; `ERROR-COUNT-94` on `i386`.
- Dependencies/integration: `llvm-mc` encoding and feature gating; validates EVEX prefix bits that distinguish normal vs `{nf}` (`...0x08...` vs `...0x0c...`) and 2-op vs 3-op (`...0x18...`/`...0x1c...`).
- Risks: very dense matrix, so missing a single variant can hide; implicit-count optimizations are not covered here, only in `shl-encopt.s`.
- Study notes: opcodes split across `0xc0/0xc1` for imm, `0xd0/0xd1` for implicit 1, and `0xd2/0xd3` for `%cl`.
