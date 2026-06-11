# Research: sources/llvm-project/llvm/test/MC/RISCV/reloc-directive.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-directive.s`
Comprehensive `.reloc` directive coverage. It tests symbol, symbol-plus-addend, and absolute operands; standard and BFD relocation names; relocations in `.text`, `.data`, `.debug_line`, and `.pseudoprobe`; and relocation attachment at both absolute offsets and symbol locations, making it the main reference for manual relocation injection in RISC-V MC tests.
