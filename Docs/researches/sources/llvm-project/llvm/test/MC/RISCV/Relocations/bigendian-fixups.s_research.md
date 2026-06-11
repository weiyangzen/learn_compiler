# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/bigendian-fixups.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/bigendian-fixups.s`
Purpose: validates that on big-endian RISC-V, instruction encodings remain little-endian while data directives follow target endianness, and same-object fixups resolve without relocations. Important symbols are `.LBB0`, `.LBB1`, `.LBB2`, `val`, and `data_label`; fixup kinds include `hi20`, `lo12_i/s`, `pcrel_hi/lo`, `jal`, and `branch`. Integration role: regression test for BE RISC-V MC encoding and assembler fixup application. Risk/study note: this is a high-value reference because it states the architectural rule explicitly: BE affects data, not instruction byte order.
