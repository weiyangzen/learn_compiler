# Research: sources/llvm-project/polly/test/CodeGen/invariant_load_canonicalize_array_baseptrs.ll

## Purpose
- checks canonicalization of array base pointers in the presence of invariant loads

## Important APIs/Data Structures
- Defined API surface: `@foo` (void return, 1 argument(s)).
- Memory modelling centers on 7 load(s), 4 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `nsw`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `start`, `loop`, `body1`, `body2`, `latch`, `exit`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.

## Risks
- Hoisting a load on the wrong path can make an originally conditional or alias-sensitive memory read execute too early.
- Incorrect preload dominance can leave generated statements using values that are unavailable on some CFG paths.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-invariant-load-hoisting < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.access.A`, `polly.access.A.load`.
