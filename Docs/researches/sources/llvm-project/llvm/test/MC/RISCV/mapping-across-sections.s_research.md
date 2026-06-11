# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-across-sections.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-across-sections.s`
Tests ELF mapping-symbol emission across section switches. The intended behavior is one `$x<ISA>` at offset 0 for each code section, one `$d` at offset 0 for the pure-data section, and no redundant `$x` when returning to `.text`; this is a focused regression for streamer state being tracked per section, not globally.
