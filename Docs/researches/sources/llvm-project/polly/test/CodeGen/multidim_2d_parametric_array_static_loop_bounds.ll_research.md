# Research: sources/llvm-project/polly/test/CodeGen/multidim_2d_parametric_array_static_loop_bounds.ll

## Purpose
- checks 2D parametric array code generation with static loop bounds The local comments add context: Derived from the following code: void foo(long n, long m, double A[n][m]) { for (long i = 0; i < 100; i++).

## Important APIs/Data Structures
- Defined API surface: `@foo` (void return, 3 argument(s)).
- Memory modelling centers on 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for.i`, `for.j`, `for.i.inc`, `end`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 2 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Region replacement: checks mention `polly.split_new_and_old`, the join between original and generated control flow.

## Risks
- Multidimensional layout reconstruction can use the wrong element size or alias extent if shape information is mismatched.
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 5 check directive line(s).
- Generated-label checks mention `polly.rtc.result`, `polly.split_new_and_old`.
