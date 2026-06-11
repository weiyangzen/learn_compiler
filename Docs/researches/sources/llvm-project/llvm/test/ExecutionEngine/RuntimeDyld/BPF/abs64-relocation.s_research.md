# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/abs64-relocation.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/abs64-relocation.s`
Purpose: BPF RuntimeDyld test for `R_BPF_64_ABS64`. Global `gbl` stores function `g`, and the check expects the data slot to equal the `.text` section address. Integration role: absolute function-address relocation for BPF. Risk: minimal.
