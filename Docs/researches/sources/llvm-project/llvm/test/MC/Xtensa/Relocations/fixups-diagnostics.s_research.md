# Research: sources/llvm-project/llvm/test/MC/Xtensa/Relocations/fixups-diagnostics.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Relocations/fixups-diagnostics.s`
This negative relocation/fixup test forces out-of-range and misaligned Xtensa fixups: 8-bit and 12-bit branches, misaligned `call0`, and loop fixups. It depends on `--mattr=+loop` and checks specific diagnostics like “fixup value out of range” and “must be 4-byte aligned.” Integration role: assembler-side relocation validation before object writing. Risk is that fixup-range math is easy to regress when instruction sizes or PC-bias logic change.
