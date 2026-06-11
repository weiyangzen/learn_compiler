# Research: sources/llvm-project/llvm/test/MC/Mips/cfi-advance-loc.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cfi-advance-loc.s`
Purpose: validates `.eh_frame` encoding of `DW_CFA_advance_loc2` and `DW_CFA_advance_loc4` on both little- and big-endian MIPS. Important symbols/configuration: one function with a 256-byte gap and another with a 65536-byte gap, checked directly in emitted `.eh_frame` bytes. Integration role: regression coverage for endian-sensitive CFI streamer encoding; risk is choosing the wrong advance opcode width or encoding lengths with host endianness.
