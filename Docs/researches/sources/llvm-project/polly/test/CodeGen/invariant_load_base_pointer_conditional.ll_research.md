# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_base_pointer_conditional.ll

## Purpose
- checks invariant base-pointer loads used only on conditional loop paths The local comments add context: void f(int **BPLoc, int *A, int N) { for (int i = 0; i < N; i++) if (i > 512).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 3 argument(s)).
- Memory modelling centers on 3 load(s), 2 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `bb`, `bb1`, `bb3`, `bb5`, `bb8`, `bb10`, `bb11`, `bb12`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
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
- Pointer-valued SCEVs and base-pointer loads are sensitive to element type, address space, and byte-offset canonicalization.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -polly-ignore-aliasing -polly-process-unprofitable -S < %s | FileCheck %s`
- FileCheck coverage: 12 check directive line(s).
- Generated-label checks mention `polly.indvar16`, `polly.preload.begin`, `polly.preload.cond`, `polly.preload.cond.result`, `polly.preload.merge`, `polly.preload.tmp6.merge`, `polly.stmt.bb5`.
