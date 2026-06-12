# Research: sources/llvm-project/polly/test/ScopInfo/non_affine_region_4.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify that both scalars (x and y) are properly written in the non-affine region and read afterwards. void f(int *A, int b) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %b)`.
- Important printed memory objects: `MemRef_A`, `MemRef_y__phi`, `MemRef_x`.
- Important printed statements: `Stmt_bb2__TO__bb7`, `Stmt_bb7`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb6`, `bb7`, `bb10`, `bb11`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 1]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_A`, `MemRef_y__phi`, `MemRef_x` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2__TO__bb7`, `Stmt_bb7`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 35 FileCheck directive lines. Representative expectations: `Region: %bb1---%bb11`; `Arrays {`; `i32 MemRef_A[*]; // Element size 4`; `i32 MemRef_y__phi; // Element size 4`; `i32 MemRef_x; // Element size 4`; `}`.
