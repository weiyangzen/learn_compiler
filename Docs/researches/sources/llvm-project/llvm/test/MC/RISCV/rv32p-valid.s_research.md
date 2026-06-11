# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32p-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32p-valid.s`
Very large positive encoding/disassembly matrix for RV32 `experimental-p`, spanning scalar, packed, saturating, widening, multiply-accumulate, compare, pack/unpack, and pair operations. Its role is opcode coverage rather than parser sugar; the obvious maintenance risk is sheer volume and dependence on exact mnemonic inventory.
