# Research: sources/llvm-project/llvm/test/MC/RISCV/option-exact-long-jump-disable.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/option-exact-long-jump-disable.s`
Split-file regression for `.option exact` disabling long-branch relaxation. `pass.s` shows undefined or in-range targets keep ordinary branch/jump relocations, while `fail.s` forces out-of-range defined targets to error instead of being automatically expanded; this is the clearest focused test of exact-mode branch semantics.
