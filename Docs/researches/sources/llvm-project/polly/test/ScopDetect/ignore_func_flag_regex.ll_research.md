# Research: sources/llvm-project/polly/test/ScopDetect/ignore_func_flag_regex.ll

## Purpose
This LLVM IR lit test checks that `-polly-ignore-func` regexes skip matching function names while still analyzing function `h`. Source comments summarize the modeled code as: Check that the flag `-polly-ignore-func` works with regexes. void f1(int* sum) { for (int i = 0; i <= 100; i++) sum += i * 3; } void f2(int* sum) { for (int i = 0; i <= 100; i++) sum += i * 3; } void g1(int* sum) { for (int i = 0; i <= 100; i++) sum += i * 3; } void h(int* sum) { for (int i = 0; i <= 100; i++) sum += i * 3; }

## Important APIs/Data Structures
Key test-facing APIs and structures are: SCoP/scop model printer; FileCheck assertions; LLVM PHI nodes. The module defines @f1, @f2, @g1, @h; external declarations used by the IR are none. Important printed or modeled data structures include the defined function(s) @f1, @f2, @g1, @h. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR through Polly detection or scop-printing passes. Control flow, PHIs, branches, calls, intrinsics, and memory accesses form candidate regions; Polly either prints a valid SCoP/region/scop model or rejects the candidate, and FileCheck validates that boundary or rejection signal. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on LLVM `opt`, `%loadNPMPolly`, SCoP detection, ScalarEvolution/alias-related analyses as required by the chosen pipeline, and FileCheck when checks are present. Some cases also depend on invariant-load hoisting, DOT output, import-JSCOP, or asserts-enabled statistics/remarks. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with the ScopDetect regression suite and protects the front door to later Polly passes. A valid region here can feed scop printing, schedule optimization, code generation, or DOT visualization; an intentional rejection prevents later passes from seeing unsupported IR. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is changing detection legality too broadly. Accepting invalid base pointers, indirect terminators, error blocks, non-affine latch conditions, or unsupported intrinsics can lead to invalid SCoPs or crashes later; rejecting too much loses optimization coverage. DOT-output tests also risk filesystem filename collisions noted in comments. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly '-polly-ignore-func=f.*,g.*' '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s
- Positive checks include: RUN: opt %loadNPMPolly '-polly-ignore-func=f.*,g.*' '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; CHECK: Function: h; CHECK-NEXT: Region: %for.cond---%for.end
- Negative checks include: CHECK-NOT: Function:
