# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-3.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/read-advance-3.s`
Three-instruction case with a folded-memory `addq (%rsp), %rsi` between two register adds, checking that the independent `addq %rdx,%r8` is not over-serialized. Integration role is a compact sanity test for read-advance plus ordinary dispatch behavior.
