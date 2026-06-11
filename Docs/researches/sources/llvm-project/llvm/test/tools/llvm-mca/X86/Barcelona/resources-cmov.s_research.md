# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-cmov.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-cmov.s`
Exhaustive `cmovcc` matrix across `w/l/q` sizes and register-vs-memory sources. Important patterns are 2-uOp reg forms for most conditions, 3-uOp reg forms for `cmovbe`/`cmova` families, and memory forms adding a load uOp and `SBPort23` pressure; study note: this is the reference table for Barcelona conditional-move costing.
