# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/rank.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/rank.s`
Purpose: small integer dependency graph used to exercise scheduler ranking and issue order, not raw instruction semantics. The eight `addl` ops create overlapping dependencies on `%eax/%edx/%ebx/%esi`, and the checks pin both exact EX-pipe splits and a long ordered timeline. Integration role is scheduler-choice regression coverage; study note: pipe-pressure fractions like `0.02/1.98` show deterministic issue placement, not just aggregate throughput.
