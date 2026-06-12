# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_escaping.ll

## Purpose
- checks the merge between a hoisted invariant value and the original value when the loaded scalar escapes the SCoP The local comments add context: int f(int *A, int *B) { // Possible aliasing between A and B but if not then *B would be // invariant. We assume this and hoist *B but need to use a merged.

## Important APIs/Data Structures
- Defined API surface: `@f` (i32 return, 2 argument(s)).
- Memory modelling centers on 7 load(s), 2 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `do.body`, `do.cond`, `do.end`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`.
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
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s | FileCheck %s`
- FileCheck coverage: 11 check directive line(s).
- Generated-label checks mention `polly.access.B`, `polly.access.B.load`, `polly.exiting`, `polly.loop_exit`, `polly.merge_new_and_old`, `polly.preload.begin`.
