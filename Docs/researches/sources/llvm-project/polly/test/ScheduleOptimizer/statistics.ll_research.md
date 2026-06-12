# Research: sources/llvm-project/polly/test/ScheduleOptimizer/statistics.ll

## Purpose
This LLVM IR lit test checks ScheduleOptimizer statistics counters and debug/stat output for optimized regions under several Polly scheduling options. Source comments summarize the modeled code as: void foo_1d(float *A) { for (long i = 0; i < 1024; i++) A[i] += i; } void foo_2d(float *A) { for (long i = 0; i < 1024; i++) for (long j = 0; j < 1024; j++) A[i + j] += i + j; } void foo_3d(float *A) { for (long i = 0; i < 1024; i++) for (long j = 0; j < 1024; j++) for (long k = 0; k < 1024; k++) A[i + j + k] += i + j + k; } void foo_4d(float *A) { for (long i = 0; i < 1024; i++) for (long j = 0; j < 1024; j++)

## Important APIs/Data Structures
Key test-facing APIs and structures are: Polly schedule optimization pass; FileCheck assertions; asserts-enabled test requirement; LLVM `getelementptr` memory access expressions; LLVM PHI nodes. The module defines @foo_1d, @foo_2d, @foo_3d, @foo_4d, @foo_zero_iterations; external declarations used by the IR are none. Important printed or modeled data structures include the defined function(s) @foo_1d, @foo_2d, @foo_3d, @foo_4d, @foo_zero_iterations. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR function(s) through `opt` with Polly scheduling passes. The IR expresses affine loop nests with loads, multiplies/adds, stores, and sometimes imported JSCOP or DeLICM-transformed state. FileCheck then observes debug messages, generated AST fragments, schedule markers, loop-vectorizer metadata, or statistics to confirm that ScheduleOptimizer chose the intended path. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on the LLVM `opt` test driver, `%loadNPMPolly`, Polly schedule optimization, ISL schedule/AST construction, and FileCheck. When target cache/register options are present, the expected output is coupled to Polly micro-kernel and macro-kernel parameter selection. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with `polly-custom<opt-isl>` and, where present, the `ast`, `codegen`, `delicm`, `simplify`, `optree`, or `import-jscop` stages. It is part of the ScheduleOptimizer suite that protects matmul/tensor-contraction recognition, tiling, packing, prevectorization, and schedule-tree emission. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is overfitting the optimizer to one schedule-tree spelling: small ISL schedule changes, target-parameter changes, or debug-message wording changes can break FileCheck while preserving semantics. Negative recognizer tests are especially important because accepting an unsupported stride, shifted index, or multi-update pattern could produce an invalid optimized schedule. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -stats -disable-output < %s 2>&1 | FileCheck %s -match-full-lines
- Requirements: REQUIRES: asserts
- Positive checks include: RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -stats -disable-output < %s 2>&1 | FileCheck %s -match-full-lines; REQUIRES: asserts; CHECK-DAG: 1 polly-opt-isl - Number of first level tiling applied; CHECK-DAG: 9 polly-opt-isl - Number of affine loops optimized; CHECK-DAG: 10 polly-opt-isl - Number of band members (original); CHECK-DAG: 10 polly-opt-isl - Number of band members (after scheduler)
