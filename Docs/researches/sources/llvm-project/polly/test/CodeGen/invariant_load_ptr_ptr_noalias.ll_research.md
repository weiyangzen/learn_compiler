# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_ptr_ptr_noalias.ll

## Purpose
- checks pointer-to-pointer invariant loads with noalias assumptions The local comments add context: void f(int ***A) { for (int i = 0; i < 1024; i++) A[42][32][i] = 0;.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 1 argument(s)).
- Memory modelling centers on 13 load(s), 2 store(s), 6 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb7`, `bb8`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-ignore-aliasing`, `-polly-invariant-load-hoisting=true`, `-polly-process-unprofitable`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-process-unprofitable '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -polly-ignore-aliasing -S < %s | FileCheck %s`
- FileCheck coverage: 9 check directive line(s).
- Generated-label checks mention `polly.access.A`, `polly.access.A.load`, `polly.access.polly.access.A.load`, `polly.access.polly.access.A.load.load`, `polly.indvar`, `polly.preload.begin`, `polly.stmt.bb2`.
