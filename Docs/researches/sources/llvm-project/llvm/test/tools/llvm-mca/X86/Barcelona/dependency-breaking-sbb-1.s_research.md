# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-sbb-1.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-sbb-1.s`
This file shows self-`sbb` is dependency-breaking for the GPR value but still serialized by the carry flag, so backend ILP remains one instruction per cycle. Important symbols are the two `sbbl` self-forms, each 2 uOps with identical port usage; study note: it is a flags-dependency test more than a register-dependency test.
