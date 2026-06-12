# Research: sources/llvm-project/polly/test/CodeGen/multiple-types-invariant-load.ll

## Purpose
- checks invariant-load hoisting where one base is used through multiple LLVM types

## Important APIs/Data Structures
- Defined API surface: `@widget` (void return, 1 argument(s)).
- Named IR data structures: `%struct.hoge`.
- Global objects used by the test: `@global`.
- Memory modelling centers on 10 load(s), 1 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `bb`, `bb4`, `bb11`, `bb12`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-allow-differing-element-types`, `-polly-invariant-load-hoisting=true`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-allow-differing-element-types '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting=true < %s | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
- Generated-label checks mention `polly.access.global.load`, `polly.access.global.load.load`.
