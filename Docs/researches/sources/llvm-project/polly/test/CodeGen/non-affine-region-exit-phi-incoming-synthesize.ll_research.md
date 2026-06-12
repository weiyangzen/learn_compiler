# Research: sources/llvm-project/polly/test/CodeGen/non-affine-region-exit-phi-incoming-synthesize.ll

## Purpose
- checks synthesis of missing incoming values for PHI nodes leaving non-affine regions The local comments add context: This caused the code generation to generate invalid code as the same BBMap was used for the whole non-affine region. When %add is synthesized for the incoming value of subregion_if first, the code for it was generated into.

## Important APIs/Data Structures
- Defined API surface: `@func` (i32 return, 1 argument(s)).
- Relevant IR attributes/flags include `nsw`.

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `subregion_entry`, `subregion_if`, `subregion_exit`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Non-affine region support integrates original branch structure with generated statement and exit handling.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- Non-affine branches can break dominance, PHI incoming values, or exit synthesis if the generated CFG is simplified incorrectly.
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.retval`, `polly.stmt.subregion_entry`, `polly.stmt.subregion_exit.region_exiting`, `polly.stmt.subregion_if`.
