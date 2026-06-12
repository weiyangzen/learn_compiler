# Research: sources/llvm-project/polly/test/CodeGen/non-affine-subregion-dominance-reuse.ll

## Purpose
- checks reuse of generated values without violating dominance in non-affine subregions The local comments add context: Check that we do not reuse the B[i-1] GEP created in block S again in block Q. Hence, we create two GEPs for B[i-1]: void f(int *A, int *B) {.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 4 load(s), 2 store(s), 7 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 11 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb5`, `bb7`, `bb8`, `bb13`, `bb14`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 10 branch instruction(s), including 3 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-verify-dom-info`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -verify-dom-info < %s | FileCheck %s`
- FileCheck coverage: 2 check directive line(s).
