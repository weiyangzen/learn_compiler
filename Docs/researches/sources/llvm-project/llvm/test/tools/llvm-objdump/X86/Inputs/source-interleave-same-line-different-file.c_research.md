# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-same-line-different-file.c

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/Inputs/source-interleave-same-line-different-file.c`
Purpose: includes the two headers on separate lines and otherwise contains no code. Integration role is generating debug info where same logical output may refer to different source files. Risk is dependent on compiler include-line behavior.
