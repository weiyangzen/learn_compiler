# Research: sources/llvm-project/llvm/test/MC/RISCV/reloc-directive-err.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/reloc-directive-err.s`
Error-path test for the `.reloc` directive with an unknown relocation name. It also checks that textual assembly printing still echoes `.reloc ..., R_INVALID, 0`, so the file covers both parser output and object-emission rejection.
