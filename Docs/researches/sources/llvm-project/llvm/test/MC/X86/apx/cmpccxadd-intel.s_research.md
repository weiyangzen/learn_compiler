# Research: sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-intel.s`
- Purpose: Intel-syntax companion for `cmpccxadd`, validating the same condition/opcode matrix and typed memory destination rendering.
- Important details: The memory operand is always the printed destination (`dword/qword ptr [...]`), followed by the two register operands, matching Intel syntax expectations. This protects the Intel parser/printer path for a nontrivial APX instruction family; study note is that the file is useful for confirming operand reordering rather than new encoding coverage.
