# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/one-idioms.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/one-idioms.s`
Barcelona regression for self-`pcmpeq*` “one idioms,” which break dependencies and produce all-ones but still consume execution resources and create register mappings. It integrates as the complement to the zero-idiom tests; risk is assuming that all dependency-breaking idioms are free at rename time.
