# Research: sources/llvm-project/polly/test/CodeGen/phi_in_exit_early_lnt_failure_3.ll

## Purpose
- regresses early-exit PHI handling failures seen in reduced LNT-style tests The local comments add context: This caused an lnt crash at some point, just verify it will run through and produce the PHI node in the exit we are looking for.

## Important APIs/Data Structures
- Defined API surface: `@_do_add` (void return, 1 argument(s)).
- External declarations/intrinsics: `@new_num`.
- Named IR data structures: `%struct.bc_struct.0.2.4.6.8.15.24.27.29.32.38.46.48.92.93.94.95.97.99.100.102.105.107.111.118.119.121`.
- Memory modelling centers on 2 load(s), 1 store(s), 6 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `uwtable`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `entry`, `if.then`, `while.cond.38.preheader`, `while.body.40.lr.ph`, `while.cond.preheader`, `while.body.lr.ph`, `while.body`, `while.body.40`.
- It uses 5 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 9 branch instruction(s), including 5 conditional branch(es).
- Calls in the flow include `@new_num`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- It relies on declared LLVM intrinsics or external functions: `@new_num`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`.
