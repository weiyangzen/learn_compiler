# Research: sources/llvm-project/polly/test/CodeGen/no-overflow-tracking.ll

## Purpose
- checks generated arithmetic when overflow tracking metadata or flags are unavailable The local comments add context: As (p + q) can overflow we have to check that we load from I[p + q] only if it does not. void f(int **I, int *A, int N, int p, int q) {.

## Important APIs/Data Structures
- Defined API surface: `@f` (void return, 5 argument(s)).
- Memory modelling centers on 8 load(s), 2 store(s), 3 getelementptr expression(s).
- Relevant IR attributes/flags include `inbounds`, `nsw`, `nuw`.

## Control Flow
- The function body is split across 5 labelled IR blocks; notable labels include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- It uses 2 PHI node(s), which are central to preserving loop-carried or branch-merged values.
- Loop structure is represented directly with PHI induction variables, comparison blocks, latch/increment blocks, and exits.
- Control transfers use 4 branch instruction(s), including 1 conditional branch(es).
- The generated path ultimately rejoins at explicit return blocks after the loop/region exits.

## Dependencies
- Lit execution depends on `opt`, `%loadNPMPolly`, and `FileCheck`; Polly-related options seen here include `-S`, `-disable-output`, `-passes=polly-custom<scops>'`, `-passes=polly<no-default-opts>'`, `-polly-invariant-load-hoisting=true`, `-polly-overflow-tracking=never`, `-polly-print-scops`.
- The test pins an LLVM target datalayout so pointer sizes and type layout match the expected generated arithmetic.

## Integration Points
- SCoP detection/printing: the file checks Polly's model before or alongside final IR generation.
- New pass manager Polly pipeline: `polly<no-default-opts>` is the main integration point for generated LLVM IR.
- Invariant-load hoisting: preloading, merge blocks, and parameter construction must agree with generated statements.
- Preload generation: `polly.preload.*` blocks are part of the expected generated CFG.

## Risks
- Overflow flags and wrap assumptions influence whether Polly may reuse arithmetic safely in guards and generated indexes.

## Test/Build Signals
- RUN lines: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s` | `opt %loadNPMPolly -polly-invariant-load-hoisting=true -polly-overflow-tracking=never '-passes=polly<no-default-opts>' -S < %s | FileCheck %s --check-prefix=IR`
- FileCheck coverage: 30 check directive line(s) with explicit prefix group(s) `IR`.
- Some invocations use `-disable-output`, so successful analysis without crashing is part of the signal.
