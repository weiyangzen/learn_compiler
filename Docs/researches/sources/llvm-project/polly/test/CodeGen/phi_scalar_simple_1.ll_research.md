# Research: sources/llvm-project/polly/test/CodeGen/phi_scalar_simple_1.ll

## Purpose
- checks basic scalar PHI mapping through Polly code generation The local comments add context: int jd(int *restrict A, int x, int N) { for (int i = 1; i < N; i++) for (int j = 3; j < N; j++).

## Important APIs/Data Structures
- Defined API surface: `@jd` (i32 return, 3 argument(s)).
- Memory modelling centers on 8 load(s), 8 store(s), 1 getelementptr expression(s), 6 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.inc`, `for.end`, `for.inc4`, `for.body3`.
- It uses 6 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`
- FileCheck coverage: 34 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`, `polly.start`, `polly.stmt.for.body`, `polly.stmt.for.cond`, `polly.stmt.for.cond1`, `polly.stmt.for.end`, `polly.stmt.for.inc`.
