# Research: sources/llvm-project/llvm/test/MC/RISCV/option-arch.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-arch.s`
Broad positive coverage for `.option arch` parsing and feature toggling. It exercises incremental `+/-` changes, full arch strings like `rv32imac`, multi-letter extensions like `zba`, experimental extensions like `zicfiss`, dependency-sensitive compression behavior, and extension names with digits; the main risk is arch-string canonicalization or dependency handling changing under new spec support.
