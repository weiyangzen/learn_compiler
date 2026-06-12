# Research: sources/llvm-project/polly/test/CodeGen/only_non_affine_error_region.ll

## Purpose
- checks handling when the only relevant SCoP body is a non-affine error region

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 2 argument(s)).
- External declarations/intrinsics: `@usage`.
- Memory modelling centers on 1 load(s).
- Relevant IR attributes/flags include `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for.body`, `for.end`, `if.then172`, `if.end174`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- Calls in the flow include `@usage`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@usage`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 1 check directive line(s).
- Generated-label checks mention `polly.start`.
