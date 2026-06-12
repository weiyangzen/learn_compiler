# Research: sources/llvm-project/polly/test/CodeGen/non-affine-phi-node-expansion-2.ll

## Purpose
- checks expansion of PHI nodes inside non-affine regions during Polly code generation

## Important APIs/Data Structures
- Defined API surface: `@hoge` (void return, 2 argument(s)).
- Memory modelling centers on 2 load(s), 2 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `noalias`, `nsw`, `nuw`.
- Metadata-sensitive pieces include `!alias.scope`, `!noalias`.

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `bb`, `bb2`, `bb3`, `bb9`, `bb10`, `bb11`, `bb16`, `bb17`.
- It uses 3 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- Alias-scope/noalias metadata is part of the observable contract.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- LLVM alias metadata integration matters for downstream optimizers and FileCheck expectations.
- Non-affine region support integrates original branch structure with generated statement and exit handling.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Missing or misplaced metadata could alter downstream alias reasoning even when the generated instructions look structurally correct.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 12 check directive line(s).
- Generated-label checks mention `polly.stmt.bb10`, `polly.stmt.bb11.exit`, `polly.stmt.bb3`, `polly.stmt.bb9`, `polly.tmp12`.
