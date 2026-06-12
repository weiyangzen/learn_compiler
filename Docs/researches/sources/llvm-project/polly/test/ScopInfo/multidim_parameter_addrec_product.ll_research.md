# Research: sources/llvm-project/polly/test/ScopInfo/multidim_parameter_addrec_product.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, parameter extraction and affine expression printing in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void foo(float *A, long *p) { for (long i = 0; i < 100; i++) for (long j = 0; j < 100; j++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(ptr %A, ptr %p)`.
- Important printed memory objects: `MemRef_p`, `MemRef_A`.
- Important printed statements: `Stmt_bb5`.

## Control Flow
- Control labels show the modeled region shape: `bb2`, `bb3`, `bb4`, `bb5`, `bb13`, `bb15`, `bb16`, `bb18`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 3 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_p`, `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb5`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 9 FileCheck directive lines. Representative expectations: `Invariant Accesses: {`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`; `[pval] -> { Stmt_bb5[i0, i1] -> MemRef_p[0] };`; `Execution Context: [pval] -> {  :  }`; `}`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`.
