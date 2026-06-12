# Research: sources/llvm-project/polly/test/ScheduleOptimizer/pattern-matching-based-opts_6.ll

## Purpose
This LLVM IR lit test checks partial-tile-prefix isolation for a GEMM whose dimensions are not evenly divisible by tile sizes, guarding against conditional expressions in unrolled inner loops. Source comments summarize the modeled code as: opt %loadNPMPolly -passes=polly-opt-isl -polly-pattern-matching-based-opts=true \ -polly-target-throughput-vector-fma=1 \ -polly-target-latency-vector-fma=8 \ -passes=polly-codegen -polly-target-1st-cache-level-associativity=8 \ -polly-target-2nd-cache-level-associativity=8 \ -polly-target-1st-cache-level-size=32768 \ -polly-target-vector-register-bitwidth=256 \ -polly-target-2nd-cache-level-size=262144 -gvn -licm...

## Important APIs/Data Structures
Key test-facing APIs and structures are: AST generation after schedule optimization; Polly AST printer; pattern-matching optimizer flag; FileCheck assertions; LLVM `getelementptr` memory access expressions; LLVM PHI nodes. The module defines @kernel_gemm; external declarations used by the IR are none. Important printed or modeled data structures include statement identifiers such as Stmt_0, Stmt_1, Stmt_for_body6; packing/copy statements such as CopyStmt_0, CopyStmt_1. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR function(s) through `opt` with Polly scheduling passes. The IR expresses affine loop nests with loads, multiplies/adds, stores, and sometimes imported JSCOP or DeLICM-transformed state. FileCheck then observes debug messages, generated AST fragments, schedule markers, loop-vectorizer metadata, or statistics to confirm that ScheduleOptimizer chose the intended path. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on the LLVM `opt` test driver, `%loadNPMPolly`, Polly schedule optimization, ISL schedule/AST construction, and FileCheck. When target cache/register options are present, the expected output is coupled to Polly micro-kernel and macro-kernel parameter selection. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with `polly-custom<opt-isl>` and, where present, the `ast`, `codegen`, `delicm`, `simplify`, `optree`, or `import-jscop` stages. It is part of the ScheduleOptimizer suite that protects matmul/tensor-contraction recognition, tiling, packing, prevectorization, and schedule-tree emission. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is overfitting the optimizer to one schedule-tree spelling: small ISL schedule changes, target-parameter changes, or debug-message wording changes can break FileCheck while preserving semantics. Negative recognizer tests are especially important because accepting an unsupported stride, shifted index, or multi-update pattern could produce an invalid optimized schedule. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-vector-fma=8 -polly-target-1st-cache-level-associativity=8 -polly-target-2nd-cache-level-assoc...
- Positive checks include: RUN: opt %loadNPMPolly -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-vector-fma=8 -polly-target-1st-cac...; CHECK: // 1st level tiling - Tiles; CHECK-NEXT: for (int c1 = 0; c1 <= 3; c1 += 1) {; CHECK-NEXT: for (int c3 = 0; c3 <= 1019; c3 += 1); CHECK-NEXT: for (int c4 = 256 * c1; c4 <= min(1019, 256 * c1 + 255); c4 += 1); CHECK-NEXT: CopyStmt_0(0, c3, c4);
