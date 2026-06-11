# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-pcmpeq.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/dependency-breaking-pcmpeq.s`
Packed self-`pcmpeq*` instructions are modeled as dependency-breaking but still executed instructions, with MMX forms slower than XMM forms and real SBPort1/SBPort5 usage. Study note: compare this with `dependency-breaking-pcmpgt.s` and `one-idioms.s` to separate three concepts: dependency breaking, zero-idiom elimination, and “all ones” idioms that still consume resources.
