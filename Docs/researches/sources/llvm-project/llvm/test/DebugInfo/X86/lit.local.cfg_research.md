# Research: sources/llvm-project/llvm/test/DebugInfo/X86/lit.local.cfg

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/lit.local.cfg`
Purpose: local lit gate for this directory. It marks the directory unsupported unless `"X86"` is present in `config.root.targets`, so all these tests only run on builds with X86 enabled. Dependency is LLVM’s lit configuration API. Risk is low; this is purely test-suite scoping.
