# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_escaping_second_scop.ll

## Purpose
- checks that an escaping invariant load remains correct across multiple SCoPs in one function The local comments add context: void fence(void); void f(int *A, int *B) { int i = 0;.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- External declarations/intrinsics: `@fence`.
- Memory modelling centers on 4 load(s), 2 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 7 labelled IR blocks; notable labels include `entry`, `stmt.S`, `do.cond`, `do.end`, `stmt.P`, `do.cond.5`, `do.end.8`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 2 conditional branch(es).
- Calls in the flow include `@fence`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-process-unprofitable`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@fence`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -polly-process-unprofitable -S < %s | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
- Generated-label checks mention `polly.stmt.stmt.P`.
