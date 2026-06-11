# Research: sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-offset-dwp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-offset-dwp.s`
Purpose: warns when a package CU contribution has non-zero abbreviation offset in its own unit header, which is invalid in this packaged context. The index supplies the abbrev contribution externally; the CU header still sets `Abbrev offset = 1`. Dependency is package-specific sanity checking on unit headers. Study note: distinguishes “raw unit correctness” from “package-correctness”.
