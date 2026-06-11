# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_common_var.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_common_var.s`
Purpose: checks GOT handling for an ELF common symbol. `load_common` uses `common_data@GOTPCREL(%rip)` with `movl` to suppress relaxation, and checks assert both GOT entry synthesis and zero-fill of `common_data`. Integration role: common-symbol materialization plus GOT access. Study note: the entry point is set to `load_common` to keep the test focused.
