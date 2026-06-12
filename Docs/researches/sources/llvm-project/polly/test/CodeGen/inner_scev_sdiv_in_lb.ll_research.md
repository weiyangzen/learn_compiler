# Research: sources/llvm-project/polly/test/CodeGen/inner_scev_sdiv_in_lb.ll

## Purpose
- exercises Polly code generation when ScalarEvolution signed-division expressions appear in generated bounds or runtime contexts The local comments add context: void f(int *A, int N) { for (int i = 0; i < N; i++) for (int j = 0; j < i / 3; j++).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 2 load(s), 1 store(s), 2 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `bb`, `bb3`, `bb5`, `bb6`, `bb11`, `bb17`, `bb18`, `bb19`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Signed-division expressions in bounds or runtime checks can be rounded or guarded incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s` | `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s --check-prefix=CODEGEN`
- FileCheck coverage: 2 check directive line(s) with explicit prefix group(s) `CODEGEN`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
