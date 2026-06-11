# Research: sources/llvm-project/llvm/test/MC/X86/apx/evex-format-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/evex-format-intel.s`
- Purpose: Intel-syntax partner to the EVEX format sampler, validating the same internal format categories under Intel printing.
- Important details: It includes one disabled `vscatterpf0dps` check noting an `AsmParser` bug, which is valuable context about known parser limitations without blocking the rest of the suite. Integration-wise this confirms syntax-independent encoding templates stay aligned; risk is mostly operand-order or memory-size spelling drift in the Intel printer.
