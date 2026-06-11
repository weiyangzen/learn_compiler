# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-add.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-add.s`
Purpose: proves command-line `--mattr` is layered on top of a region’s ISA mapping symbol when non-conflicting, allowing an otherwise unknown Xqcilia instruction to decode. Important content is a 6-byte `.insn` and two runs with/without `--mattr=+xqcilia`. Integration role is merging dynamic disassembler features with object-local ISA state; risk is feature-set merge policy.
