# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/LoongArch/ELF_LoongArch_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/LoongArch/ELF_LoongArch_relocations.s`
Purpose: broad LoongArch64 RuntimeDyld relocation suite. It covers absolute split immediates (`ABS_HI20`, `ABS_LO12`, `ABS64_LO20`, `ABS64_HI12`), branch forms (`B26`, `CALL36`), PC-relative address materialization, GOT PC-relative forms, and large-range PC/GOT sequences in custom-mapped sections. Integration role: comprehensive instruction-fixup coverage for LoongArch ELF. Risk: encoding checks are dense and rely on carefully chosen mapped section addresses.
