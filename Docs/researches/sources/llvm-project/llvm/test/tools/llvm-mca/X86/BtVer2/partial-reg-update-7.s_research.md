# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-7.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/partial-reg-update-7.s`
`sete %r9b`, `movzbl %al, %eax`, shift, multiply, compare: a mixed-width integer chain. It studies how byte production, zero-extension, and later full-width arithmetic interact in the scheduler; the risk is subtle because the comments do not fully spell out the hazard, so the timeline is the main evidence.
