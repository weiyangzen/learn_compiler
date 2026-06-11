# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse41.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse41.s`
Purpose: covers SSE4.1 blend, dot-product, extract/insert, packed min/max, sign/zero-extension moves, packed multiply, `ptest`, and rounding instructions. Important symbols are immediate-controlled ops (`blend*`, `dpp*`, `round*`, `extractps`, `insertps`) and the checks distinguishing very cheap blends from much heavier `dpps`, `pmulld`, and rounding instructions. Dependencies are SSE4.1 instruction definitions plus `llvm-mca`/FileCheck and Haswell port scheduling. Risks: vector-control instructions have complex semantics that are not functionally verified here; only one immediate pattern is used per family. Study notes: many extend/move forms are single-uOp port-5 operations, memory forms add load ports as usual, `extract*` store forms consume full store resources, and dot-product/rounding families are among the more expensive SSE4.1 entries.
