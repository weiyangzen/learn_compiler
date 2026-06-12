# Research: sources/llvm-project/polly/test/CodeGen/inv-load-lnt-crash-wrong-order-2.ll

## Purpose
- regresses an invariant-load-hoisting code generation crash caused by load/preload ordering in a reduced LNT case The local comments add context: This crashed our codegen at some point, verify it runs through.

## Important APIs/Data Structures
- Defined API surface: `@build_eq` (void return, 0 argument(s)).
- External declarations/intrinsics: `@malloc`.
- Named IR data structures: `%struct.EqState.41.74.107.272.602.635.701.734.767.899.998.1229.2449.2482.2647.2680.2779.2911.3010.3036`, `%struct.Rule.33.66.99.264.594.627.693.726.759.891.990.1221.2441.2474.2639.2672.2771.2903.3002.3018`, `%struct.Production.29.62.95.260.590.623.689.722.755.887.986.1217.2437.2470.2635.2668.2767.2899.2998.3014`, `%struct.anon.9.42.75.240.570.603.669.702.735.867.966.1197.2417.2450.2615.2648.2747.2879.2978.3011`, `%struct.Declaration.13.46.79.244.574.607.673.706.739.871.970.1201.2421.2454.2619.2652.2751.2883.2982.3012`, `%struct.Term.18.51.84.249.579.612.678.711.744.876.975.1206.2426.2459.2624.2657.2756.2888.2987.3013`, `%struct.anon.0.30.63.96.261.591.624.690.723.756.888.987.1218.2438.2471.2636.2669.2768.2900.2999.3015`, `%struct.Elem.12.45.78.243.573.606.672.705.738.870.969.1200.2420.2453.2618.2651.2750.2882.2981.3021`.
- Memory modelling centers on 6 load(s), 1 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 12 labelled IR blocks; notable labels include `entry`, `for.cond.preheader`, `for.cond.260.preheader`, `for.cond.316.preheader`, `for.body.265`, `for.cond.400.preheader`, `for.body.321`, `land.lhs.true.331`.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 10 branch instruction(s), including 8 conditional branch(es).
- Calls in the flow include `@malloc`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@malloc`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- The primary risk is a regression from valid reduced IR to a Polly crash or LLVM verifier failure.
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
