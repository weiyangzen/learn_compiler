# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_large_pic_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_large_pic_relocations.s`
Purpose: large-code-model PIC relocation coverage for `GOTPC64` and `GOT64`. `test_lg_pic_GOT` computes GOT base from `.L0$pb`; `test_gotpc64` and `test_got64` check 64-bit deltas to `_GLOBAL_OFFSET_TABLE_` and a GOT entry for `named_data`. Integration role: ensures large-model absolute-immediate forms are supported. Risk: only data/GOT address formation is checked.
