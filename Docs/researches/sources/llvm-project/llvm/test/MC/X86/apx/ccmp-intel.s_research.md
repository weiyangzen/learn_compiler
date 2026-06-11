# Research: sources/llvm-project/llvm/test/MC/X86/apx/ccmp-intel.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-intel.s`
- Purpose: Intel-syntax counterpart to the full APX CCMP coverage.
- Important details: same major blocks as AT&T: `dfv` flag-set encodings, exhaustive condition-code/operand/width matrix, case-insensitive flag spellings, `{evex} cmp` aliasing to `ccmpt`, and condition-code alias spellings; Intel memory size annotations are explicit throughout.
- Integration/risk/study notes: validates the Intel parser maps into the same CCMP opcode/flag machinery as AT&T. Because the matrix is huge, it is the main regression net for Intel-form CCMP support and alias resolution.
