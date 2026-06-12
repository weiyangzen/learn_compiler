# Research: sources/llvm-project/polly/test/CodeGen/invariant_verify_function_failed_2.ll

## Purpose
- regresses invalid IR/function-verifier failures from invariant-load code generation The local comments add context: Check we generate valid code.

## Important APIs/Data Structures
- Defined API surface: `@compute_colocated` (void return, 3 argument(s)).
- Named IR data structures: `%struct.s`.
- Global objects used by the test: `@enc_picture`.
- Memory modelling centers on 8 load(s), 2 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `nsw`, `nuw`, `uwtable`.
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `for.body2414`, `if.else2454`, `if.then2457`, `cond.false2468`, `if.else2493`, `for.inc2621`, `if.end2624`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- OpenMP runtime lowering is part of the generated-code dependency surface.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- The primary risk is a regression from valid reduced IR to a Polly crash or LLVM verifier failure.
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s -check-prefix=SCOPS` | `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true %s | FileCheck %s`
- FileCheck coverage: 26 check directive line(s) with explicit prefix group(s) `SCOPS`.
- Generated-label checks mention `polly.start`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
