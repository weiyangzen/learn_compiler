# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-mmx.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-mmx.s`
Purpose: broad Haswell regression suite for MMX scalar moves, pack/unpack ops, arithmetic, shifts, compares, multiply, logical ops, and `emms`. Important symbols include the MMX register class `%mm*`, the `emms` side-effect marker, and instruction-table checks spanning cheap ALU ops through expensive state-reset behavior. Dependencies are MMX instruction definitions, `llvm-mca`, FileCheck, and the Haswell scheduling model; integration role is to preserve legacy-MMX modeling. Risks: MMX is legacy and less commonly exercised, so stale expectations may persist; `emms` and MMX/SSE state interactions are only represented as modeled costs. Study notes: many basic MMX ops are `1` uOp with `0.50` throughput, memory forms add the expected load pressure, pack ops are heavier, and `emms` is modeled as extremely expensive (`31` uOps, throughput `10.00`).
