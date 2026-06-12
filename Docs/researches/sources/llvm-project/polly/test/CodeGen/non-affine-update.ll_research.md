# Research: sources/llvm-project/polly/test/CodeGen/non-affine-update.ll

## Purpose
- checks update/writeback behavior in non-affine control regions The local comments add context: void non-affine-update(double A[], double C[], double B[]) { for (int i = 0; i < 10; i++) { if (A[i] >= 6).

## Important APIs/Data Structures
- Defined API surface: `@non-affine-update` (void return, 3 argument(s)).
- Memory modelling centers on 3 load(s), 2 store(s), 8 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb5`, `bb9`, `bb13`, `bb14`, `bb15`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly-custom<import-jscop;codegen>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- The test depends on JScop import and therefore on the transformed schedule/access annotations expected by `polly-custom<import-jscop;codegen>`.

## Integration Points
- JScop import: transformed domains/schedules feed directly into CodeGen checks.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -S < %s | FileCheck %s`
- FileCheck coverage: 9 check directive line(s).
- Generated-label checks mention `polly.access.B`, `polly.access.C`, `polly.indvar`, `polly.stmt.bb2`, `polly.stmt.bb5`, `polly.stmt.bb9`.
