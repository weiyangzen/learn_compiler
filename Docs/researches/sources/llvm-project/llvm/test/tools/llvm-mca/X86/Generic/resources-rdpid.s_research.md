# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdpid.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-rdpid.s`
Purpose: validates `rdpid %rax`. Important modeled metadata is `1 uOp / 100 cyc / 0.33 RT` with side effects and balanced SBPort0/1/5 pressure. Integration role: keeps this special register-read instruction out of ordinary integer scheduling buckets. Study note: as a one-line test, it mainly guards instruction recognition and special-operation classification.
