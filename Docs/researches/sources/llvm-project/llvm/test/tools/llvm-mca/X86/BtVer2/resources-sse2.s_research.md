# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse2.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-sse2.s`
- Purpose: massive SSE2/BtVer2 coverage for FP64, integer SIMD, MMX/XMM transfer, cache flush/fences, and non-temporal movement.
- Important configuration/symbols: same harness; includes `clflush`, `lfence`, `mfence`, `maskmovdqu`, wide conversion families, XMM/MMX bridge ops, packed integer arithmetic/shifts/unpacks, and FP64 arithmetic. Canonicalized compare mnemonics again appear in checks.
- Dependencies/integration: this is effectively the primary BtVer2 regression matrix for SSE2 scheduling, spanning FPU, vector integer, AGU, and store-control resources. `maskmovdqu` is a standout with `63` uOps and large multi-resource pressure.
- Risks/study notes: highest-maintenance file in this set because tiny backend model changes ripple through hundreds of assertions. Pay attention to extreme cases: `maskmovdqu`, `sqrtpd/sqrtsd`, `divpd/divsd`, and conversion ops with 2-uOp register forms vs 1-uOp memory forms. It also shows how BtVer2 models some XMM/GPR/MMX transfers asymmetrically.
