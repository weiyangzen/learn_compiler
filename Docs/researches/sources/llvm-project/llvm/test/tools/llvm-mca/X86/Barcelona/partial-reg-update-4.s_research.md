# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-4.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-4.s`
`imulw %ax,%bx` and `lzcntw %ax,%bx` serialize because both interact with the same partial destination, and `addw %cx,%bx` extends that chain. Risk is that `lzcntw` looks independent from its source, but the destination merge semantics dominate here.
