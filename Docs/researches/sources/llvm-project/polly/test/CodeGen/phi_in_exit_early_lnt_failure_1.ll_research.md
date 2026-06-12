# Research: sources/llvm-project/polly/test/CodeGen/phi_in_exit_early_lnt_failure_1.ll

## Purpose
- regresses early-exit PHI handling failures seen in reduced LNT-style tests The local comments add context: This caused an lnt crash at some point, just verify it will run through.

## Important APIs/Data Structures
- Defined API surface: `@rsdec_204` (void return, 1 argument(s)).
- Global objects used by the test: `@recd`.
- Memory modelling centers on 1 load(s), 1 store(s).
- Relevant IR attributes/flags include `nsw`, `nuw`.

## Control Flow
- The function body is split across 7 labelled IR blocks; notable labels include `entry`, `if.then`, `for.body`, `for.body.6`, `for.body.16`, `for.body.29`, `for.end.38`.
- It uses 3 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 5 branch instruction(s), including 5 conditional branch(es).

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Scalar/PHI code generation integrates SSA value remapping with values used outside generated statements.

## Risks
- PHI remapping errors can silently change scalar values at region exits or across loop latches.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 4 check directive line(s).
- Generated-label checks mention `polly.merge_new_and_old`.
