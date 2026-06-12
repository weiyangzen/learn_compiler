# Research: sources/llvm-project/polly/test/CodeGen/multiple-types-invariant-load-2.ll

## Purpose
- checks invariant-load hoisting where one base is used through multiple LLVM types

## Important APIs/Data Structures
- Defined API surface: `@hoge` (void return, 1 argument(s)).
- Memory modelling centers on 2 load(s).
- Metadata-sensitive pieces include `!llvm.ident`, `!tbaa`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `bb`, `bb3`, `bb4`, `bb7`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-allow-differing-element-types`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-allow-differing-element-types < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
