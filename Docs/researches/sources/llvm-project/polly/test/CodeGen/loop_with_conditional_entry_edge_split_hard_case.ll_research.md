# Research: sources/llvm-project/polly/test/CodeGen/loop_with_conditional_entry_edge_split_hard_case.ll

## Purpose
- checks code generation for a conditional loop entry requiring careful edge splitting The local comments add context: Test case to trigger the hard way of creating a unique entering edge for the SCoP. It is triggered because the entering edge here: %while.begin --> %if is __not__ critical.

## Important APIs/Data Structures
- Defined API surface: `@jd` (void return, 2 argument(s)).
- External declarations/intrinsics: `@f`.
- Memory modelling centers on 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 7 labelled IR blocks; notable labels include `entry`, `while.begin`, `if`, `for.cond`, `for.body`, `for.inc`, `while.end`.
- It uses 1 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 6 branch instruction(s), including 3 conditional branch(es).
- Calls in the flow include `@f`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@f`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Region replacement: checks mention `polly.split_new_and_old`, the join between original and generated control flow.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 11 check directive line(s).
- Generated-label checks mention `polly.merge_new_and_old`, `polly.split_new_and_old`, `polly.start`.
