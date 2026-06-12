# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_loop_ub.ll

## Purpose
- checks invariant-load hoisting when the loaded value is also the loop upper bound The local comments add context: void f(int *A, int *UB) { for (int i = 0; i < *UB; i++) A[i] = 0;.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 2 load(s), 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `bb`, `bb1`, `bb4`, `bb6`, `bb7`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-process-unprofitable`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -polly-process-unprofitable -S < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
