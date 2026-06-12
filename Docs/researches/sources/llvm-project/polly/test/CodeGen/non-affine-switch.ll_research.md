# Research: sources/llvm-project/polly/test/CodeGen/non-affine-switch.ll

## Purpose
- checks generation of non-affine switch control flow inside a SCoP The local comments add context: void f(int *A, int N) { for (int i = 0; i < N; i++) switch (A[i]) {.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 4 load(s), 2 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `sw.bb`, `sw.bb.3`, `sw.epilog`, `for.inc`, `for.end`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 1 conditional branch(es).
- The IR includes 1 switch instruction(s), so generated code must preserve multi-way non-affine control.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`
- FileCheck coverage: 8 check directive line(s).
- Generated-label checks mention `polly.indvar`, `polly.stmt.for.body`, `polly.stmt.sw.bb`, `polly.stmt.sw.bb.3`, `polly.stmt.sw.epilog.exit`.
