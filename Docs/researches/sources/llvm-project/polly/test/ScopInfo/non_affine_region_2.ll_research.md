# Research: sources/llvm-project/polly/test/ScopInfo/non_affine_region_2.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation, phi/scalar dependency modeling in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify the scalar x defined in a non-affine subregion is written as it escapes the region. In this test the two conditionals inside the region are expressed as two PHI nodes with two incoming values each.

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %b)`.
- Important printed memory objects: `MemRef_A`, `MemRef_x_2__phi`.
- Important printed statements: `Stmt_bb3__TO__bb18`, `Stmt_bb18`.

## Control Flow
- Control labels show the modeled region shape: `bb2`, `bb3`, `bb7`, `bb9`, `bb10`, `bb13`, `bb15`, `bb16`, `bb17`, `bb18`, `bb20`, `bb21`.
- Instruction mix relevant to ScopInfo: 4 phi, 2 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 1]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_A`, `MemRef_x_2__phi` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb3__TO__bb18`, `Stmt_bb18`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 21 FileCheck directive lines. Representative expectations: `Region: %bb2---%bb21`; `Statements {`; `Stmt_bb3__TO__bb18`; `Domain :=`; `{ Stmt_bb3__TO__bb18[i0] : 0 <= i0 <= 1023 };`; `Schedule :=`.
