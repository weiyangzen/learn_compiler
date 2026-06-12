# Research: sources/llvm-project/polly/test/CodeGen/non-affine-region-phi-references-in-scop-value.ll

## Purpose
- checks references from non-affine-region PHIs into generated SCoP values The local comments add context: This test verifies that values defined in another scop statement and used by PHI-nodes in non-affine regions are code generated correctly. void foo(long A[], float B[], long *x) {.

## Important APIs/Data Structures
- Defined API surface: `@foo` (void return, 3 argument(s)).
- Memory modelling centers on 3 load(s), 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `bb`, `bb1`, `bb2`, `bb3`, `bb5`, `bb9`, `bb11`, `bb12`.
- It uses 4 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-allow-nonaffine-loops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-allow-nonaffine-loops -S < %s | FileCheck %s`
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.j.0`, `polly.stmt.bb3`, `polly.stmt.bb3.entry`, `polly.subregion.iv`.
