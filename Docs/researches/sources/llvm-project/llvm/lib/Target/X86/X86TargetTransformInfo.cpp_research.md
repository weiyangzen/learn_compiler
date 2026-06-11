# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp/chunk-9e8f0a7bde1b-00001-of-00002_research.md` |
| 2 | 262144-364790 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp/chunk-9e8f0a7bde1b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9e8f0a7bde1b-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp`

This chunk implements much of LLVM’s X86-specific `TargetTransformInfo` cost model. It answers optimizer cost queries using X86 subtarget features, legalized machine value types, and hand-maintained instruction cost tables. The visible code is performance-model infrastructure, not instruction selection itself.

Important symbols and configuration:
- `CostKindCosts` stores separate costs for `TCK_RecipThroughput`, `TCK_Latency`, `TCK_CodeSize`, and `TCK_SizeAndLatency`, returning `std::nullopt` for unspecified entries.
- `CostKindTblEntry` and `TypeConversionCostKindTblEntry` adapt generic LLVM cost-table helpers to the four-cost-kind model.
- `X86TTIImpl::getPopcntSupport`, cache size/associativity, register class/count, register bit width, load/store vector width, and interleave factor expose basic target properties from `ST`.
- `getArithmeticInstrCost` is a large X86 arithmetic model. It legalizes types through `getTypeLegalizationCost`, maps LLVM opcodes to ISD opcodes through `TLI`, then checks feature-specific tables in priority order: GFNI, AVX512 variants, AVX2, AVX, XOP, SSE levels, SLM/GLM special costs, and scalar X86/X64 fallbacks.
- `getShuffleCost` models vector shuffle kinds, including broadcasts, transposes, subvector extract/insert, in-lane shuffles, split-vector legalization, and feature-specific shuffle instructions such as `vpermb`, `vpermt2*`, `vperm*`, `pshufb`, `palignr`, `shufps`, and blends.
- `getCastInstrCost` contains extensive conversion tables for AVX512BW/DQ/F/VL, AVX2, AVX, F16C, SSE4.1, and SSE2. It distinguishes direct simple `MVT` matches from legalized-type fallbacks.
- `getCmpSelInstrCost` models compare/select, adding predicate-specific expansion costs for unsupported vector comparisons and then checking feature tables.
- `getIntrinsicInstrCost` maps LLVM intrinsics such as `abs`, `bitreverse`, `bswap`, `ctlz`, `cttz`, `ctpop`, `fshl`, `fshr`, saturating arithmetic, min/max, sqrt, and overflow intrinsics to ISD-like cost entries.
- `getAtomicMemIntrinsicMaxElementSize` reports `16`.
- `getVectorInstrCost` begins modeling extract/insert element costs, including variable-index stack lowering, `vXi1` extraction via `MOVMSK`, split-vector register moves, and cheap `pinsr`/`pextr`/`insertps`-style cases. The chunk ends mid-function.

Dependencies and integration role:
- Depends heavily on `X86Subtarget` feature predicates through `ST`, including `hasAVX512`, `hasBWI`, `hasDQI`, `hasAVX2`, `hasAVX`, `hasXOP`, `hasSSE*`, `hasGFNI`, `hasBMI`, `hasLZCNT`, `hasPOPCNT`, `useSLMArithCosts`, and `useGLMDivSqrtCosts`.
- Uses `TargetLowering` (`TLI`) for opcode-to-ISD mapping and LLVM type legalization.
- Uses LLVM IR/type utilities (`Type`, `VectorType`, `FixedVectorType`, `CmpInst`, `IntrinsicCostAttributes`, `InstructionCost`) and cost lookup helpers from `llvm/CodeGen/CostTable.h`.
- This file feeds LLVM middle-end decisions such as vectorization, SLP, loop interleaving, intrinsic expansion, and instruction combining profitability for X86.

Notable behavior:
- Multiplication by powers of two is modeled as shifts, and negative powers of two as shift plus negate/subtract.
- Signed division/remainder by power-of-two constants is modeled as shift/add sequences; unsigned division/remainder by powers of two becomes shift/and.
- Vector division without favorable constant lowering is deliberately made very expensive to discourage vectorization.
- Constant or foldable broadcast loads can be free on AVX/AVX2 paths.
- `bfloat` shuffle costs are treated like `half`.
- Sign-extending vector compare masks can be free on non-AVX512 or some non-BWI paths when extending back to the comparison element width.
- `f16` conversions not covered by hardware tables are assigned an arbitrary high libcall-like cost of `64`.
- Fast-math `noNaNs` can reduce `FMAXNUM`/`FMINNUM` intrinsic costs to a single instruction.
- Scalar `bswap` may be free when folded into load/store with fast `MOVBE`.

Risks:
- The cost tables are dense, feature-ordered, and partially overlapping; ordering changes can silently affect optimizer choices.
- Many numbers are heuristic or based on representative CPUs, scheduler models, or comments such as Agner Fog references. They are not guaranteed to match every CPU under a feature set.
- Some entries only specify reciprocal throughput, leaving other cost kinds unspecified and falling through.
- Several comments mark incomplete modeling, including overflow vector intrinsics, AVX512DQ/VL cast coverage, and shuffle/legalization FIXME cases.
- Recursive cost queries are used for lowered idioms; changes must avoid accidental cycles or inconsistent legalization assumptions.
- Partial chunk ends inside `getVectorInstrCost`, so later extract/insert logic is not visible here.

Study notes:
- Read this as optimizer policy: it estimates profitability, not exact codegen.
- When adding a new X86 feature cost, check both direct simple-MVT tables and legalized fallback tables.
- For vector code, always consider legalization multiplier `LT.first`; many returned costs are table cost multiplied by the number of legal parts.
- Cost kind matters: throughput, latency, code size, and size-plus-latency are intentionally different models.
- Tests for this area should inspect optimizer decisions and generated code patterns, especially for vectorization, shuffles, casts, and intrinsic lowering.

### Chunk 2: `chunk-9e8f0a7bde1b-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetTransformInfo.cpp`

Partial view of X86 `TargetTransformInfo` cost modeling. This chunk implements many `X86TTIImpl` hooks that LLVM vectorizers, inliner, constant hoisting, loop strength reduction, and intrinsic expansion use to decide whether transformations are profitable or ABI-safe for X86 subtargets.

Purpose:
- Models scalarization, shuffle, memory, masked memory, gather/scatter, reduction, interleaved access, immediate materialization, address computation, and branch costs.
- Encodes many X86 feature-dependent choices via `ST` subtarget predicates such as `hasAVX512()`, `hasAVX2()`, `hasSSE41()`, `hasBWI()`, `hasVBMI()`, `hasBMI()`, `hasEGPR()`, `preferGather()`, and `preferScatter()`.
- Provides legality/profitability hooks for masked loads/stores, nontemporal memory ops, gather/scatter, alternate add/sub instructions, vectorized addressing, interleaved vectorization, and reduction expansion.

Important symbols and behavior:
- `getScalarizationOverhead()` refines generic scalarization costs, especially for 128-bit lanes, insert/extract subvector costs, `vXi1` extraction via `MOVMSK`, and SLP poison-source insertion heuristics.
- `getReplicationShuffleCost()` has AVX-512-specific promotion logic for narrow element replication shuffles, including promotion from `i1/i8/i16` to legal shuffle widths and cast costs.
- `getMemoryOpCost()` estimates load/store throughput by legalizing vector types, splitting memory ops, accounting for subvector insert/extract, scalarization for tiny ops, uniform loads, constant stores, and slow unaligned 32-byte accesses.
- `getMaskedMemoryOpCost()` routes illegal masked memory through scalarized mask/value extraction plus branches and scalar memops; legal cases account for promotion, mask expansion, AVX-512 vs pre-AVX512 maskmov costs, and scalar APX masked ops.
- `getGatherScatterOpCost()` and `getGSVectorCost()` model legal gather/scatter with split factors, index-width reduction for AVX-512 `VF >= 16`, and high fallback overheads when gather/scatter is not profitable.
- `getArithmeticReductionCost()` and `getMinMaxReductionCost()` contain ISA-specific cost tables for SSE2/SSE4.1/AVX/AVX2/AVX512/SLM and fall back to generic reductions for unsupported shapes.
- Immediate-cost hooks, `getIntImmCost*()`, guide constant hoisting and treat many instruction operands as free when X86 can encode them directly or later lowering rewrites them.
- ABI/inlining hooks, `areInlineCompatible()` and `areTypesABICompatible()`, require callee features to be a subset of caller features and guard vector/aggregate calls when AVX-512 register availability differs.
- Interleaved memory cost hooks use AVX-512 formulas/tables and large SSE/AVX2 lookup tables for deinterleave/interleave shuffle sequences.

Dependencies visible in the chunk:
- LLVM IR types and instructions: `Type`, `VectorType`, `FixedVectorType`, `Instruction`, `StoreInst`, `GetElementPtrInst`, `CallBase`, `Function`, `IntrinsicInst`.
- LLVM codegen/value types: `EVT`, `MVT`, `ISD`, `TargetLoweringBase::AddrMode`.
- Cost model APIs: `InstructionCost`, `TargetTransformInfo`, `MemIntrinsicCostAttributes`, `IntrinsicCostAttributes`, `CostTblEntry`, `CostTableLookup`.
- Data/layout and analysis helpers: `DL`, `TLI`, `ScalarEvolution`, `SCEV`, `APInt`, `APIntOps::ScaleBitMask`, `KnownBits`, `computeKnownBits`.
- X86 subtarget feature model via `X86Subtarget *ST`.

Integration role:
- This file is the X86 backend’s target-specific answer to generic LLVM optimization questions: “is this legal?”, “how much does it cost?”, and “should this transformation happen?”
- Vectorizers depend on these hooks for scalarization, reductions, interleaving, gather/scatter, address computation, and masked memory decisions.
- Inlining depends on the ABI compatibility checks to avoid unsafe feature-crossing inlines.
- Constant hoisting depends on immediate-cost decisions to avoid obscuring immediates that X86 encodes cheaply.
- Memcmp expansion and intrinsic expansion use these hooks to choose load sizes and scalar/vector expansion strategies.

Risks and caveats:
- Many costs are heuristic or table-driven; comments explicitly mention IACA-derived throughput, rough Intel-provided gather/scatter overheads, and approximate discounted interleaved costs.
- Some paths assume fixed vectors and assert on legalization invariants; scalable vectors are mostly not handled in this visible chunk.
- Several `FIXME`/`TODO` notes indicate known gaps: AVX512 predicate mask handling, exact insertion padding behavior, recent `fdiv` speculation assumptions, memcmp three-way vector compare performance, and incomplete interleaved data-type/stride coverage.
- Cost values may become stale as lowering changes; several tables are tied to “instruction sequences that codegen currently generates.”
- ABI checks for vectors/aggregates are conservative and contain FIXME notes about vector size and aggregate element inspection.

Study notes:
- Read this as policy code for LLVM optimizers, not lowering code: most functions estimate or approve transformations rather than emit instructions.
- Track three recurring inputs: legalized type from `getTypeLegalizationCost()`, subtarget feature predicates from `ST`, and generic fallback behavior from `BaseT`.
- For vector memory costs, pay attention to the distinction between original IR vector shape, legalized vector shape, 128-bit XMM lanes, and final split memory operations.
- For reductions and interleaved accesses, the cost tables are central ABI/performance knowledge: opcode/factor plus `MVT` selects a hand-modeled sequence cost.
- Conservative fallbacks to `BaseT` are common when the type is unsupported, non-simple, scalarized, masked in unsupported ways, or outside the modeled ISA envelope.
