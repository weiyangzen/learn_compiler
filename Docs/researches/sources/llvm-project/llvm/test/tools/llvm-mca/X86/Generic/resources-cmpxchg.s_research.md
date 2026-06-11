# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-cmpxchg.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-cmpxchg.s`
Purpose: tests `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed forms. Important expected result is that all four are modeled identically here: `3 uOps / 6 cyc / 1.00 RT`, both `MayLoad` and `MayStore`, with substantial SBPort4 and SBPort23 usage. Integration role: locks the generic model for wide compare-and-exchange regardless of explicit `lock` spelling. Study note: the lack of differentiation between locked and unlocked forms is a modeling choice worth remembering when interpreting llvm-mca output versus real hardware behavior.
