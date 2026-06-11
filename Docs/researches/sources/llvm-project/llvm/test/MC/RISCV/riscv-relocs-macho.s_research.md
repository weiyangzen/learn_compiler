# Research: sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/riscv-relocs-macho.s`
Broad Mach-O relocation coverage for text and embedded data. It spans `%pcrel_hi/%lo`, `%got_pcrel_hi`, long-distance `%pcrel_lo` addend handling, call/tail branch relocations, absolute `%hi/%lo`, and in-text data/subtractor relocations; this is the densest Mach-O backend reference in the set and is highly sensitive to relocation ordering and PC-relative offset math.
