# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_sequence.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_line_sequence.yaml`
Purpose: checks verifier catches a line table row whose address decreases from the previous row. The prologue is ordinary v2 DWARF, but `DW_LNS_advance_pc` uses a huge wrapped value so the next row sorts earlier; integration is monotonic-address validation in line sequences, and the risk is unsigned arithmetic/overflow masking the decrease.
