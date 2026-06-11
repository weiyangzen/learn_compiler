# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/zip.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zip.s`
Positive encoder/disassembler test matrix for SME2 `zip`, spanning `.b/.h/.s/.d/.q`, pair-destination forms, and 4-register list-to-list forms. The file’s normalization checks show LLVM prints canonical list syntax even if the input used slightly different spacing or brace formatting. Integration role is identical to `uzp.s` but for the `zip` opcode family; risk is maintenance churn because the file is long and highly repetitive.
