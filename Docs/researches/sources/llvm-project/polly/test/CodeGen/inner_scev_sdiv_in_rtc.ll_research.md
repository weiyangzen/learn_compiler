# Research: sources/llvm-project/polly/test/CodeGen/inner_scev_sdiv_in_rtc.ll

## Purpose
- exercises Polly code generation when ScalarEvolution signed-division expressions appear in generated bounds or runtime contexts The local comments add context: This will just check that we generate valid code here. void f(int *A, int *B) { for (int i = 0; i < 1024; i++).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 3 argument(s)).
- Memory modelling centers on 1 load(s), 1 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb9`, `bb11`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Signed-division expressions in bounds or runtime checks can be rounded or guarded incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
