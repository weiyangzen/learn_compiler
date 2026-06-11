# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-cmp.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-cmp.s`
Minimal test showing `cmp %eax, %eax` is dependency-breaking with respect to the old `EAX` value: it only needs to produce flags for the following `cmovae`. Integration role is to keep `llvm-mca` from inventing a RAW on the compared register; risk: this does not remove the real EFLAGS dependency into `cmovae`.
