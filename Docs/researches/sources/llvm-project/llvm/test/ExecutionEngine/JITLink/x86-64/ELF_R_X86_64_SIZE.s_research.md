# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_SIZE.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_R_X86_64_SIZE.s`
Purpose: tests `R_X86_64_SIZE32` and `R_X86_64_SIZE64` using `main@SIZE` expressions in both text and data, plus an intentional overflow case. Important detail: `main@SIZE + 2` and `+1` should fit, but `main@SIZE - 32` under `OVERFLOW` must exceed signed 32-bit fixup limits. Integration role: verifies ELF size-relocation evaluation and diagnostics. Study note: the failure message mentions target `(main + addend)` rather than a raw symbol address.
