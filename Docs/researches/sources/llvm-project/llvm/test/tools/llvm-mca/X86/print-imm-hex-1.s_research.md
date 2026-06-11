# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/print-imm-hex-1.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/print-imm-hex-1.s`
Purpose: AT&T-syntax printer normalization for immediates. Four equivalent spellings of shift amount `5` must print as decimal by default and as `0x5` with `-print-imm-hex`; the instruction metrics remain unchanged. Risk: parser normalization is only indirectly covered through printer output.
