# Research: sources/llvm-project/polly/test/CodeGen/phi_loop_carried_float.ll

## Purpose
- checks loop-carried floating-point PHI values in generated code The local comments add context: float f(float *A, int N) { float tmp = 0; for (int i = 0; i < N; i++).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- Memory modelling centers on 5 load(s), 4 store(s), 1 getelementptr expression(s), 5 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 6 labelled IR blocks; notable labels include `bb`, `bb1`, `bb3`, `bb4`, `bb8`, `exit`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`
- FileCheck coverage: 24 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`, `polly.start`, `polly.stmt.bb1`, `polly.stmt.bb4`.
