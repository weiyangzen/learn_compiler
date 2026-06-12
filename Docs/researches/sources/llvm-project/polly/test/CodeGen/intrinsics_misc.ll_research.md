# Research: sources/llvm-project/polly/test/CodeGen/intrinsics_misc.ll

## Purpose
- verifies that non-semantic or side-condition LLVM intrinsics are handled without polluting optimized SCoP statements The local comments add context: Verify that we remove the misc intrinsics  from the optimized SCoP. int A[1024]; void jd() {.

## Important APIs/Data Structures
- Defined API surface: `@jd` (void return, 0 argument(s)).
- External declarations/intrinsics: `@llvm.donothing`, `@llvm.assume`, `@llvm.expect.i1`, `@llvm.invariant.start`, `@llvm.invariant.end`.
- Global objects used by the test: `@A`.
- Memory modelling centers on 3 load(s), 2 store(s), 4 getelementptr expression(s), 1 alloca(s).
- Relevant IR attributes/flags include `inbounds`, `nounwind`, `nsw`, `nuw`, `uwtable`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.cond2`, `for.body4`, `for.inc`, `for.end`, `for.inc11`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- Calls in the flow include `@llvm.`, `@llvm.assume`, `@llvm.donothing`, `@llvm.expect.i1`, `@llvm.invariant.end`, `@llvm.invariant.start`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-aa-pipeline=basic-aa`, `-passes=polly<no-default-opts>'`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@llvm.donothing`, `@llvm.assume`, `@llvm.expect.i1`, `@llvm.invariant.start`, `@llvm.invariant.end`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.
- Leaving non-semantic intrinsics inside generated statements can produce invalid or misleading optimized SCoP code.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`
- FileCheck coverage: 9 check directive line(s).
