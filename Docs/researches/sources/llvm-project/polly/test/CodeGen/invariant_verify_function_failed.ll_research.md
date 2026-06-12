# Research: sources/llvm-project/polly/test/CodeGen/invariant_verify_function_failed.ll

## Purpose
- regresses invalid IR/function-verifier failures from invariant-load code generation The local comments add context: This crashed at some point as the pointer returned by the call to @__errno_location is invariant and defined in the SCoP but not loaded. Therefore it is not hoisted and consequently not available.

## Important APIs/Data Structures
- Defined API surface: `@fileblobSetFilename` (void return, 0 argument(s)).
- External declarations/intrinsics: `@__errno_location`.
- Memory modelling centers on 2 load(s).
- Relevant IR attributes/flags include `nounwind`, `readnone`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `if.end`, `land.lhs.true`, `if.then.12`, `if.end.18`, `if.then.21`, `if.end.27`, `cleanup`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 4 conditional branch(es).
- Calls in the flow include `@__errno_location`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-disable-output`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-print-detect`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@__errno_location`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- The primary risk is a regression from valid reduced IR to a Polly crash or LLVM verifier failure.
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-print-detect -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
