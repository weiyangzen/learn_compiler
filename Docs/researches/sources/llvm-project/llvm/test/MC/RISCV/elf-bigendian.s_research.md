# Research: sources/llvm-project/llvm/test/MC/RISCV/elf-bigendian.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/elf-bigendian.s`
- Purpose: validates ELF header generation for big-endian RISC-V triples.
- Important symbols/config: checks `elf32-bigriscv` and `elf64-bigriscv`, `DataEncoding: BigEndian`, `Machine: EM_RISCV`, and zero flags for `riscv32be`/`riscv64be`.
- Dependencies/integration: ties target triple parsing to ELF container selection.
- Risks/study notes: `nop` is only a payload anchor; the real contract is header shape. This is ABI/tooling-relevant because endianness bugs surface at object format level first.
