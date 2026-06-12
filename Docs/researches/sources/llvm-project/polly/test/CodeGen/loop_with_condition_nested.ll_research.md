# Research: sources/llvm-project/polly/test/CodeGen/loop_with_condition_nested.ll

## Purpose
- checks nested loop code generation with conditional control inside the SCoP The local comments add context: #include <string.h> #define N 1024 int A[N];.

## Important APIs/Data Structures
- Defined API surface: `@loop_with_condition` (void return, 0 argument(s)), `@main` (i32 return, 0 argument(s)).
- External declarations/intrinsics: `@llvm.memset.p0.i64`.
- Global objects used by the test: `@A`, `@B`.
- Memory modelling centers on 4 load(s), 3 store(s), 4 getelementptr expression(s).
- Relevant IR attributes/flags include `nounwind`.

## Control Flow
- The function body is split across 10 labelled IR blocks; notable labels include `bb0`, `bb1`, `bb2`, `bb4`, `bb6`, `bb7`, `bb8`, `bb9`.
- It uses 4 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 33 branch instruction(s), including 14 conditional branch(es).
- Calls in the flow include `@llvm.memset.p0.i64`, `@loop_with_condition`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-aa-pipeline=basic-aa`, `-disable-output`, `-passes='print<loops>'`, `-passes=polly-custom<ast>'`, `-passes=polly<no-default-opts>'`, `-polly-print-ast`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- It relies on declared LLVM intrinsics or external functions: `@llvm.memset.p0.i64`.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- The main risk is semantic drift between the original reduced IR and Polly's generated replacement region.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s` | `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly<no-default-opts>' < %s | opt -passes='print<loops>' -disable-output 2>&1 | FileCheck %s -check-prefix=LOOPS`
- FileCheck coverage: 7 check directive line(s) with explicit prefix group(s) `LOOPS`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
