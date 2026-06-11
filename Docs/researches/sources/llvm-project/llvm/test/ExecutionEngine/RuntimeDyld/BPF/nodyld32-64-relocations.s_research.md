# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/nodyld32-64-relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/BPF/nodyld32-64-relocations.s`
Purpose: tests that `R_BPF_64_64` and `R_BPF_64_NODYLD32` are ignored. `_main` loads address of `a`, but checks require the immediate low 32 bits and BTF reference `btf_a` to remain zero; `a` itself in BSS must also be zero. Integration role: no-op/ignored relocation policy for BPF plus resilience with BTF metadata present. Study note: `.BTF` content is included specifically to generate the ignored relocation case.
