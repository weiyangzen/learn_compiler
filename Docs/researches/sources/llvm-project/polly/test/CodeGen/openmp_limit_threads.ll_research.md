# Research: sources/llvm-project/polly/test/CodeGen/openmp_limit_threads.ll

## Purpose
- checks OpenMP code generation thread-limit plumbing The local comments add context: Ensure that the provided thread numbers are forwarded to the OpenMP calls. void storePosition(int *A) { for (int i = 0; i < 1024; i++).

## Important APIs/Data Structures
- Defined API surface: `@storePosition` (void return, 1 argument(s)).
- Memory modelling centers on 1 store(s), 1 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 9 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc4`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 8 branch instruction(s), including 2 conditional branch(es).
- Calls in the flow include `@GOMP_parallel_loop_runtime_start`, `@__kmpc_push_num_threads`.
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-passes=polly<no-default-opts>'`, `-polly-num-threads=1`, `-polly-num-threads=4`, `-polly-omp-backend=LLVM`, `-polly-parallel`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.
- OpenMP runtime lowering is part of the generated-code dependency surface.

## Integration Points
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-parallel -S < %s | FileCheck %s --check-prefix=AUTO` | `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-parallel -polly-num-threads=1 -S < %s | FileCheck %s --check-prefix=ONE` | `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-parallel -polly-num-threads=4 -S < %s | FileCheck %s --check-prefix=FOUR` ...
- FileCheck coverage: 0 check directive line(s) with explicit prefix group(s) `AUTO`, `FOUR`, `LIBOMP-AUTO`, `LIBOMP-FOUR`, `LIBOMP-ONE`, `ONE`.
