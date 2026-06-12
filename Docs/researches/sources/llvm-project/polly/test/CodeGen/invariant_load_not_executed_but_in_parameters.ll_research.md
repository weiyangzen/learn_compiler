# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_not_executed_but_in_parameters.ll

## Purpose
- guards a case where an invariant load is referenced as a parameter even though its statement is not executed The local comments add context: Check that this does not crash as the invariant load is not executed (thus not preloaded) but still referenced by one of the parameters.

## Important APIs/Data Structures
- Defined API surface: `@_Z13dotableswitchP9Classfile` (i32 return, 1 argument(s)).
- External declarations/intrinsics: `@llvm.umul.with.overflow.i64`, `@_Znam`, `@_Znwm`, `@_ZN3ExpC2Ejj7Exptype4Type2OpPS_jjP4Case`, `@__gxx_personality_v0`, `@_ZdlPv`, `@_Z10doluswitchP9Classfile`, `@_ZN4Exp_C2E7Exptype4Type2Op`.
- Named IR data structures: `%struct.Exp.204.248.358`, `%struct.Exp_.200.244.354`, `%struct.Id.199.243.353`, `%union.anon.1.198.242.352`, `%union.anon.2.201.245.355`, `%union.anon.3.202.246.356`, `%union.anon.4.203.247.357`, `%struct.Classfile.218.262.372`.
- Global objects used by the test: `@currpc`, `@bufflength`, `@inbuff`, `@stkptr`, `@donestkptr`.
- Memory modelling centers on 3 load(s).
- Relevant IR attributes/flags include `noalias`, `nonnull`, `nounwind`, `readnone`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`.

## Control Flow
- The function body is split across 12 labelled IR blocks; notable labels include `entry`, `entry.split`, `while.body.lr.ph`, `while.body`, `while.cond.while.end_crit_edge`, `while.end`, `invoke.cont`, `for.body.lr.ph`.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 9 branch instruction(s), including 4 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-disable-output`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@llvm.umul.with.overflow.i64`, `@_Znam`, `@_Znwm`, `@_ZN3ExpC2Ejj7Exptype4Type2OpPS_jjP4Case`, `@__gxx_personality_v0`, `@_ZdlPv`, `@_Z10doluswitchP9Classfile`, `@_ZN4Exp_C2E7Exptype4Type2Op`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`
- FileCheck coverage: 0 check directive line(s).
- The test is primarily a no-crash/no-verifier-failure compile signal because output is disabled.
- There is no FileCheck assertion in this file; the lit command passing is the observable signal.
