# Research: sources/llvm-project/llvm/test/MC/RISCV/macho-offset-relocations.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/macho-offset-relocations.s`
Mach-O relocation test for `%pcrel_hi/%pcrel_lo` pairs where the LO12 use is far enough away to need an explicit addend relocation. Important symbols are `Lpcrel_hi0` and `_glob`, and the file checks both `llvm-objdump` and `llvm-otool` views; study this for Apple-format handling of PC-relative addends.
