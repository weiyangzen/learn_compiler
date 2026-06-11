# Research: sources/llvm-project/llvm/test/MC/RISCV/mapping-within-section.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/mapping-within-section.s`
Checks mapping-symbol transitions inside one `.text` section as code and data directives interleave. The key offsets are `$x` at `0x0`, `$d` at `0x4`, and `$x` again at `0x64`; study this if you need to understand how non-instruction data directives affect mapping-symbol classification.
