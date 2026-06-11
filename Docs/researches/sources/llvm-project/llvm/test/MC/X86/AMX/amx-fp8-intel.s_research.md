# Research: sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-intel.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/amx-fp8-intel.s`
Purpose: Intel-syntax mirror of the AMX FP8 encoding test. Important instructions are the same FP8 matrix ops, but operand order is Intel-style while the bytes remain identical to the AT&T file. Risk: mostly parser/pretty-printer syntax coverage. Study note: helpful for verifying LLVM’s Intel-syntax operand reversal on ternary AMX ops.
