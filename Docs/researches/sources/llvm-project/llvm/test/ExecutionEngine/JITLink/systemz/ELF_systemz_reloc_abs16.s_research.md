# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs16.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_abs16.s`
Purpose: success/failure coverage for `R_390_16`. Symbol `P` is an 8-byte object whose last halfword is relocated against absolute `X`; check asserts the final 64-bit object equals `X`, and error path expects “Pointer16 fixup” range failure at `0x10000`. Integration role: verifies 16-bit absolute range enforcement. Study note: `.short X` is the mechanism that forces the relocation kind.
