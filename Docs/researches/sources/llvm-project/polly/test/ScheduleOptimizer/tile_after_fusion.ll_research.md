# Research: sources/llvm-project/polly/test/ScheduleOptimizer/tile_after_fusion.ll

## Purpose
This LLVM IR lit test checks the interaction between loop fusion and tiling, ensuring tiling is applied after fusion in the generated schedule tree. Source comments summarize the modeled code as: void tf(int C[256][256][256], int A0[256][256][256], int A1[256][256][256]) { for (int i = 0; i < 256; ++i) for (int j = 0; j < 256; ++j) for (int k = 0; k < 256; ++k) C[i][j][k] += A0[i][j][k]; for (int i = 0; i < 256; ++i) for (int j = 0; j < 256; ++j) for (int k = 0; k < 256; ++k) C[i][j][k] += A1[i][j][k]; } The tile_after_fusion.ll test has two statements in separate loop nests and checks whether they are til...

## Important APIs/Data Structures
Key test-facing APIs and structures are: AST generation after schedule optimization; Polly AST printer; FileCheck assertions; LLVM `getelementptr` memory access expressions; LLVM PHI nodes. The module defines @tf; external declarations used by the IR are none. Important printed or modeled data structures include statement identifiers such as Stmt_for_body34, Stmt_for_body6. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR function(s) through `opt` with Polly scheduling passes. The IR expresses affine loop nests with loads, multiplies/adds, stores, and sometimes imported JSCOP or DeLICM-transformed state. FileCheck then observes debug messages, generated AST fragments, schedule markers, loop-vectorizer metadata, or statistics to confirm that ScheduleOptimizer chose the intended path. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on the LLVM `opt` test driver, `%loadNPMPolly`, Polly schedule optimization, ISL schedule/AST construction, and FileCheck. When target cache/register options are present, the expected output is coupled to Polly micro-kernel and macro-kernel parameter selection. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with `polly-custom<opt-isl>` and, where present, the `ast`, `codegen`, `delicm`, `simplify`, `optree`, or `import-jscop` stages. It is part of the ScheduleOptimizer suite that protects matmul/tensor-contraction recognition, tiling, packing, prevectorization, and schedule-tree emission. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is overfitting the optimizer to one schedule-tree spelling: small ISL schedule changes, target-parameter changes, or debug-message wording changes can break FileCheck while preserving semantics. Negative recognizer tests are especially important because accepting an unsupported stride, shifted index, or multi-update pattern could produce an invalid optimized schedule. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly -polly-isl-arg=--no-schedule-serialize-sccs '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s
- Positive checks include: RUN: opt %loadNPMPolly -polly-isl-arg=--no-schedule-serialize-sccs '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s; CHECK-LABEL: :: isl ast :: tf :: %for.cond---%for.end56; CHECK: 1st level tiling - Tiles; CHECK-NEXT: for (int c0 = 0; c0 <= 7; c0 += 1); CHECK-NEXT: for (int c1 = 0; c1 <= 7; c1 += 1); CHECK-NEXT: for (int c2 = 0; c2 <= 7; c2 += 1) {
