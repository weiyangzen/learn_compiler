# Research: sources/llvm-project/polly/test/CodeGen/non_affine_float_compare.ll

## Purpose
- checks non-affine control driven by floating-point comparisons The local comments add context: void f(float *A) { for (int i = 0; i < 1024; i++) if (A[i] == A[i - 1]).

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 1 argument(s)).
- Memory modelling centers on 8 load(s), 4 store(s), 8 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 7 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb8`, `bb12`, `bb13`, `bb14`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-allow-nonaffine-branches`, `-verify-dom-info`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-allow-nonaffine-branches -S -verify-dom-info < %s | FileCheck %s`
- FileCheck coverage: 26 check directive line(s).
- Generated-label checks mention `polly.indvar`, `polly.indvar_next`, `polly.loop_cond`, `polly.stmt.bb12`, `polly.stmt.bb12.`, `polly.stmt.bb2`, `polly.stmt.bb8`.
