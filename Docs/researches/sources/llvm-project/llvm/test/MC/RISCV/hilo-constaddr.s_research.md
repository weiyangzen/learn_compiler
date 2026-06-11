# Research: sources/llvm-project/llvm/test/MC/RISCV/hilo-constaddr.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/hilo-constaddr.s`
- Purpose: positive constant-address test for `%hi/%lo` with a fixed absolute `.equ`.
- Important symbols/config: `.equ addr, 0xdeadbeef`; `lui t0, %hi(addr)` must become `0xdeadc`, and `%lo(addr)` becomes `-0x111`, showing carry into the high 20 bits when low bit 11 is set.
- Dependencies/integration: validates assembler constant splitting logic without relocations.
- Risks/study notes: this is the canonical study case for RISC-V high/low rounding rules on absolute constants.
