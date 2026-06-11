# Research: sources/llvm-project/llvm/test/MC/X86/2011-09-06-NoNewline.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/2011-09-06-NoNewline.s`
Purpose: regression that `llvm-mc` handles a one-line x86 assembly file without a trailing newline. Important content is the single `movl %gs:8, %eax`; integration role is pure parser robustness. Risk: no encoding/output check, only success. Study note: the `PR10869` comment anchors the historical bug.
