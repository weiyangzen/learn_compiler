# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse2.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-sse2.s`
Purpose: SSE2 counterpart to the SSE1 file, covering packed/scalar double FP, integer XMM ops, conversion families, cache-control/fence instructions, non-temporal stores, and MMX/XMM transfer instructions. Important symbols are the wide opcode surface plus checks that capture distinct classes: cheap logical/move ops, heavier integer multiplies, very expensive `div*`/`sqrt*`, and side-effect operations like `clflush`, `lfence`, `mfence`, and `maskmovdqu`. Dependencies are SSE2/X86 scheduling definitions, `llvm-mca`, and FileCheck. Risks: very broad generated data can hide localized mistakes, especially around MMX/XMM crossover ops and fence modeling. Study notes: Haswell models many XMM integer ops similarly to SSE1 MMX analogues but with XMM load costs, most simple ops hit port 5 or port 1, memory forms add ports 2/3, and divider-backed instructions dominate `HWFPDivider`.
