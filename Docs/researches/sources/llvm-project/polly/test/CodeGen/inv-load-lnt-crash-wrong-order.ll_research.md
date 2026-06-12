# Research: sources/llvm-project/polly/test/CodeGen/inv-load-lnt-crash-wrong-order.ll

## Purpose
- regresses an invariant-load-hoisting code generation crash caused by load/preload ordering in a reduced LNT case The local comments add context: This crashed our codegen at some point, verify it runs through.

## Important APIs/Data Structures
- Defined API surface: `@build_eq` (void return, 0 argument(s)).
- External declarations/intrinsics: `@malloc`.
- Named IR data structures: `%struct.EqState.41.74.107.338.503.866.932.965.998.1064.2052.2151.2184.2606`, `%struct.Rule.33.66.99.330.495.858.924.957.990.1056.2044.2143.2176.2588`, `%struct.Production.29.62.95.326.491.854.920.953.986.1052.2040.2139.2172.2584`, `%struct.anon.9.42.75.306.471.834.900.933.966.1032.2020.2119.2152.2581`, `%struct.Declaration.13.46.79.310.475.838.904.937.970.1036.2024.2123.2156.2582`, `%struct.Term.18.51.84.315.480.843.909.942.975.1041.2029.2128.2161.2583`, `%struct.anon.0.30.63.96.327.492.855.921.954.987.1053.2041.2140.2173.2585`, `%struct.Elem.12.45.78.309.474.837.903.936.969.1035.2023.2122.2155.2591`.
- Memory modelling centers on 6 load(s), 1 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 12 labelled IR blocks; notable labels include `entry`, `for.cond.preheader`, `for.cond.316.preheader`, `for.cond.400.preheader`, `for.body.321`, `land.lhs.true.331`, `if.then.334`, `land.lhs.true.369`.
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
