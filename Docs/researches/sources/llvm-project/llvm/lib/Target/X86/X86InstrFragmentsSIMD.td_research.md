# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFragmentsSIMD.td

Source group: `group-006623-1f10fd2918dd`
Grouped report: `Docs/researches/groups/group-006623-1f10fd2918dd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFragmentsSIMD.td`

Purpose: this TableGen file is the X86 SIMD pattern-fragment catalog for LLVM’s X86 backend. It defines `SDNode`, `SDTypeProfile`, `PatFrag`, `PatFrags`, `PatLeaf`, and `SDNodeXForm` building blocks that later instruction definitions and pattern multiclasses reuse when selecting MMX/SSE/AVX/AVX-512 operations from SelectionDAG and, in a few cases, GlobalISel-compatible predicates.

Important symbols/configuration:
- MMX basics: `MMX_X86movd2w`, `MMX_X86movw2d`, `load_mmx`.
- Core SIMD op families: FP min/max (`X86fmin`, `X86fmax`, strict and associative variants), FP bitwise ops (`X86fand`, `X86for`, `X86fxor`, `X86fandn`), reciprocal/rsqrt, horizontal ops, compares (`X86cmps`, `X86cmpp`, `X86cmpm`, `X86cmpmm`), shuffles/permutations (`X86pshufb`, `X86PShufd`, `X86Shufp`, `X86VPerm*`, `X86VAlign`), conversions/truncations/rounding (`X86vfpext`, `X86vfpround`, `X86cvt*`, `X86vtrunc*`), masked load/store/compress/expand fragments, and newer ISA nodes for BF16/FP16/VNNI/GFNI/AVX10-style FP8-ish conversions.
- Reusable type profiles are central: `SDTX86VFCMP`, `SDTX86Cmps`, `SDTVtrunc`, `SDTShuff*`, `SDTFP*Round`, `SDTVnni`, and many conversion-specific profiles constrain operand/result vector shape, scalar element type, immediates, and mask types.
- Strict FP handling is systematic: many ops have `let IsStrictFP = true` definitions with `SDNPHasChain`, plus `X86any_*` `PatFrags` that accept either strict or non-strict forms.
- Memory and alignment matching is heavily encoded in fragments such as `alignedload`, `alignedstore`, `memop`, `masked_load_aligned`, and scalar-load helpers like `sse_load_f32`. These use inline C++ predicates over `LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `MemIntrinsicSDNode`, and `Subtarget->hasSSEUnalignedMem()`.

Dependencies:
- Relies on LLVM TableGen infrastructure and X86 backend-specific enums/helpers such as `X86ISD::*`, `X86::getVPCMPImmForCond`, `X86::getSwappedVPCMPImm`, `getExtractVEXTRACTImmediate`, `getInsertVINSERTImmediate`, `getPermuteVINSERTCommutedImmediate`, `isProfitableToFormMaskedOp`, `CurDAG->MaskedVectorIsZero`, and `Subtarget`.
- Depends on core DAG node classes and predicates (`LoadSDNode`, `StoreSDNode`, `MaskedLoadSDNode`, `MaskedStoreSDNode`, `MemIntrinsicSDNode`, `CondCodeSDNode`, `ISD::*`, `MVT::*`, `APInt`).
- Some fragments include `GISelPredicateCode`, so the file also bridges into GlobalISel matching behavior for aligned memory ops and similar predicates.

Integration role:
- This is not an instruction encoding file; it is a shared semantic layer that normalizes how many X86 SIMD instructions are described and matched.
- Later `.td` files can reference concise fragments like `loadv16i8`, `X86any_vfpext`, `masked_store_aligned`, or `X86pcmpm` instead of rebuilding types/predicates each time.
- It also preserves backend policy in one place: strict-vs-nonstrict FP legality, mask profitability, memory alignment constraints, scalar-to-vector load canonicalization, and immediate synthesis for compare/shuffle instructions.

Risks:
- This file is extremely dense and type-sensitive; small mistakes in `SDTypeProfile` constraints can silently mis-match or over-match patterns.
- Many predicates encode backend policy in C++ snippets inside TableGen. Changes here can affect both SelectionDAG and GlobalISel matching in non-obvious ways.
- `X86any_*` fragments intentionally collapse strict and non-strict forms; useful for reuse, but easy to misuse if a caller requires strict FP side-effect ordering.
- Alignment fragments (`alignedload`, `memop`, masked aligned variants) are correctness-sensitive for targets where unaligned accesses are conditional on subtarget support.
- The file mixes legacy ISA support (MMX/XOP/SSE4A) and very new ISA nodes (AVX-512, BF16, AVX10 conversion nodes), so naming and semantics need careful cross-checking before edits.

Study notes:
- Read it by category, not linearly: compare/FP math, shuffles, conversions, masked memory, then helper fragments.
- The recurring pattern is: define a type profile, define one or more `SDNode`s, then add `PatFrag` wrappers for legality/canonicalization/use-count/alignment.
- Immediate-producing transforms (`SDNodeXForm`) and one-use fragments (`*_su`) are especially important because they encode profitability and instruction-form constraints that are easy to miss if only reading instruction definitions elsewhere.
