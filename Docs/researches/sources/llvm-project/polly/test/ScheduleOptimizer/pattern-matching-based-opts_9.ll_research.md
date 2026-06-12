# Research: sources/llvm-project/polly/test/ScheduleOptimizer/pattern-matching-based-opts_9.ll

## Purpose
This LLVM IR lit test checks pattern-matching optimization on a GEMM-shaped loop nest that is expected to reach the optimized schedule/AST path. Source comments summarize the modeled code as: /* C := A * B + C */ /* Elements of the matrices A, B, C have the char type. */ /* The type size of elements of the matrix multiplication operands is used to determine the parameters of the code produced by the optimization of the matrix multiplication (e.g. bounds of the loops of the loop nest, the innermost loop body). This test checks the form of the generated loop nest. See getMicroKernelParams and getMacroKer...

## Important APIs/Data Structures
Key test-facing APIs and structures are: Polly schedule optimization pass; pattern-matching optimizer flag; FileCheck assertions; LLVM `getelementptr` memory access expressions; LLVM PHI nodes. The module defines @kernel_gemm; external declarations used by the IR are none. Important printed or modeled data structures include statement identifiers such as Stmt_for_body6. The IR itself uses basic blocks, branch conditions, induction PHIs, `load`/`store`, and `getelementptr` expressions as the raw material for Polly's region, domain, schedule, and access modeling.

## Control Flow
The test feeds the IR function(s) through `opt` with Polly scheduling passes. The IR expresses affine loop nests with loads, multiplies/adds, stores, and sometimes imported JSCOP or DeLICM-transformed state. FileCheck then observes debug messages, generated AST fragments, schedule markers, loop-vectorizer metadata, or statistics to confirm that ScheduleOptimizer chose the intended path. The source-level loop sketch in comments, when present, maps onto LLVM basic blocks with induction PHIs and latch branches. The FileCheck patterns focus on the observable control-flow product: detected region names, generated `for` loops, copy statements, vectorization markers, debug recognizer messages, or absence of a valid SCoP.

## Dependencies
This file depends on the LLVM `opt` test driver, `%loadNPMPolly`, Polly schedule optimization, ISL schedule/AST construction, and FileCheck. When target cache/register options are present, the expected output is coupled to Polly micro-kernel and macro-kernel parameter selection. The test is intentionally narrow: all behavioral evidence comes from this file's RUN lines, comments, IR, declarations, and checks.

## Integration Points
It integrates with `polly-custom<opt-isl>` and, where present, the `ast`, `codegen`, `delicm`, `simplify`, `optree`, or `import-jscop` stages. It is part of the ScheduleOptimizer suite that protects matmul/tensor-contraction recognition, tiling, packing, prevectorization, and schedule-tree emission. Downstream integration is through lit: the file is consumed as an input module, not as a library. Its named function(s), target triple/datalayout when present, and exact pass flags are part of the regression contract.

## Risks
The main risk is overfitting the optimizer to one schedule-tree spelling: small ISL schedule changes, target-parameter changes, or debug-message wording changes can break FileCheck while preserving semantics. Negative recognizer tests are especially important because accepting an unsupported stride, shifted index, or multi-update pattern could produce an invalid optimized schedule. Because many checks match textual debug or printer output, legitimate changes to naming, statement ordering, pass spelling, or ISL pretty-printing may require coordinated test updates. Conversely, weakening the checks would reduce coverage of the specific recognizer/detection corner case this file preserves.

## Test/Build Signals
- RUN command(s): RUN: opt %loadNPMPolly -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-vector-fma=8 -polly-target-1st-cache-level-associativity=8 -polly-target-2nd-cache-level-assoc...; RUN: opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s --check-prefix=DEPENDENCES
- Positive checks include: RUN: opt %loadNPMPolly -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-vector-fma=8 -polly-target-1st-cac...; RUN: opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s --check-prefix=DEPENDENCES; DEPENDENCES: RAW dependences:; DEPENDENCES-NEXT: { }; DEPENDENCES-NEXT: WAR dependences:; DEPENDENCES-NEXT: { }
