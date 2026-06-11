# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-sbb-2.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-sbb-2.s`
Mixed chain proving `sbbl %eax,%eax` need not wait for `imull` to produce the old `EAX` value, but must still wait for `addl` to produce EFLAGS. Integration role is to distinguish data dependency elimination from implicit flag dependency preservation.
