# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse2.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse2.s`
- Purpose: broad SSE2 regression file covering double-precision FP, integer SIMD on XMM, MMX/XMM transfers, fences, cache flush, non-temporal stores, and shifts/shuffles.
- Important config/symbols: includes special instructions `clflush`, `lfence`, `mfence`, `maskmovdqu`, `movnt*`, `movdq2q`, `movq2dq`, and many conversion families (`cvt*`, `cvtt*`).
- Dependencies: Lunarlake `llvm-mca` instruction tables with `FileCheck`; uses x86_64 triple.
- Integration role: foundational coverage for the SSE2 scheduler model, especially where XMM integer and FP domains overlap and where legacy MMX interop persists.
- Risks: huge golden block is sensitive to any port-model rebalance; some latencies are conspicuously large (`100`, `512`, `518`), suggesting modeled penalties or placeholders rather than simple pipeline depth.
- Study notes: register-only data-movement ops can be zero-uOp or low-cost; memory operands typically add load-port 20/21/22 use; many SIMD ALU ops are cheap, while `sqrt*`, `div*`, conversions to/from MMX, and fencing/cache ops are significantly heavier.
