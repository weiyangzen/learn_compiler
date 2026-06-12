# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_scalar_dep.ll

## Purpose
- checks scalar dependences that interact with invariant-load hoisting The local comments add context: void f(int *restrict A, int *restrict B) { for (int i = 0; i < 1024; i++) auto tmp = *B;.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 5 load(s), 2 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb2.split`, `bb4`, `bb5`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-ignore-aliasing`, `-polly-invariant-load-hoisting=true`, `-polly-process-unprofitable`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -polly-ignore-aliasing -polly-process-unprofitable -S < %s | FileCheck %s`
- FileCheck coverage: 7 check directive line(s).
- Generated-label checks mention `polly.access.B`, `polly.access.B.load`, `polly.indvar`, `polly.preload.begin`, `polly.stmt.bb2.split`.
