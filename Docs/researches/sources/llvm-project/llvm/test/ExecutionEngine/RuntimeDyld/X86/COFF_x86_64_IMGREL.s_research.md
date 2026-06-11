# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64_IMGREL.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/COFF_x86_64_IMGREL.s`
Purpose: specific test for `@IMGREL` and `SECREL32` on COFF/x86-64. Instruction immediates in `F` reference `.text` and `.rdata` RVAs relative to a large `target-addr-start`; data label `rel1` uses `.secrel32 string`. Integration role: verifies image-relative relocation math is RVA-based, not absolute-address based. Risk: relies on chosen target base.
