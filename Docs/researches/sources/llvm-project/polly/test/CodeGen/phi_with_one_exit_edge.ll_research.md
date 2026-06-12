# Research: sources/llvm-project/polly/test/CodeGen/phi_with_one_exit_edge.ll

## Purpose
- checks PHI generation for a single exiting edge

## Important APIs/Data Structures
- Defined API surface: `@foo` (float return, 2 argument(s)).
- Memory modelling centers on 1 load(s), 1 store(s).

## Control Flow
- The function body is split across 4 labelled IR blocks; notable labels include `entry`, `entry.split`, `loopA`, `next`.
- It uses 4 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 3 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 6 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`.
