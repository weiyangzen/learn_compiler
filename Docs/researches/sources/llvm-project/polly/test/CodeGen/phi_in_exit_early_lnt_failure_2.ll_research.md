# Research: sources/llvm-project/polly/test/CodeGen/phi_in_exit_early_lnt_failure_2.ll

## Purpose
- regresses early-exit PHI handling failures seen in reduced LNT-style tests The local comments add context: This caused an lnt crash at some point, just verify it will run through and produce the PHI node in the exit we are looking for.

## Important APIs/Data Structures
- Defined API surface: `@dbisect` (void return, 4 argument(s)).
- Memory modelling centers on 3 load(s), 2 store(s), 2 alloca(s).

## Control Flow
- The function body is split across 8 labelled IR blocks; notable labels include `entry`, `entry.split`, `if.end`, `for.inc`, `for.cond.for.end_crit_edge`, `for.end`, `if.then.46`, `if.end.47`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 7 branch instruction(s), including 3 conditional branch(es).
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
- FileCheck coverage: 8 check directive line(s).
- Generated-label checks mention `polly.exiting`, `polly.merge_new_and_old`, `polly.start`.
