# Research: sources/llvm-project/polly/test/ScopDetect/intrinsics_1.ll

## Purpose
This LLVM IR lit test checks that allowed math/library intrinsics and calls inside a loop do not block SCoP detection. Source comments summarize the modeled code as: #include "math.h" void jd(int *restrict A, float *restrict B) { for (int i = 0; i < 1024; i++) { A[i] = pow(ceil(log10(sqrt(i))), floor(log2(i))); B[i] = fabs(log(sin(i)) + exp2(cos(i))) + exp(i); } } ModuleID = '/home/johannes/repos/polly/test/ScopDetect/intrinsics.ll'

## Important APIs/Data Structures
Key test-facing APIs and structures are: SCoP detection printer; FileCheck assertions; LLVM `getelementptr` memory access expressions; LLVM PHI nodes. The module defines @jd; external declarations used by the IR are @ceil, @__log10_finite, @llvm.sqrt.f64, @floor, @__log2_finite, @llvm.pow.f64, @fabs, @__log_finite, @sin, @__exp2_finite, @cos, @__exp_finite. Important printed or modeled data structures include the defined function(s) @jd. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR through Polly detection or scop-printing passes. Control flow, PHIs, branches, calls, intrinsics, and memory accesses form candidate regions; Polly either prints a valid SCoP/region/scop model or rejects the candidate, and FileCheck validates that boundary or rejection signal. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on LLVM `opt`, `%loadNPMPolly`, SCoP detection, ScalarEvolution/alias-related analyses as required by the chosen pipeline, and FileCheck when checks are present. Some cases also depend on invariant-load hoisting, DOT output, import-JSCOP, or asserts-enabled statistics/remarks. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with the ScopDetect regression suite and protects the front door to later Polly passes. A valid region here can feed scop printing, schedule optimization, code generation, or DOT visualization; an intentional rejection prevents later passes from seeing unsupported IR. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is changing detection legality too broadly. Accepting invalid base pointers, indirect terminators, error blocks, non-affine latch conditions, or unsupported intrinsics can lead to invalid SCoPs or crashes later; rejecting too much loses optimization coverage. DOT-output tests also risk filesystem filename collisions noted in comments. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s
- Positive checks include: RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s; CHECK: Valid Region for Scop: for.cond => for.end
