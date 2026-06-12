# Research: sources/llvm-project/polly/test/ScopInfo/parameter_with_constant_factor_in_add.ll
## Purpose
Validates Polly ScopInfo behavior for parameter extraction and affine expression printing in `@BPredPartitionCost`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Check that the access function of the store is simple and concise ModuleID = 'bugpoint-reduced-simplified.bc' Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Defined IR function(s): `@BPredPartitionCost(ptr %A)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_body276`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond261.preheader.lr.ph`, `for.cond261.preheader`, `for.cond273.preheader`, `for.body276`, `for.end291`, `for.inc299`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 1 load, 2 store, 0 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `MustWriteAccess := [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@BPredPartitionCost`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body276`, tying CFG blocks to Polly schedule domains.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 3 FileCheck directive lines. Representative expectations: `p0: {0,+,(-1 + (sext i32 (-1 * %smax188) to i64))<nsw>}<%for.cond261.preheader>`; `MustWriteAccess := [Reduction Type: NONE] [Scalar: 0]`; `[p_0] -> { Stmt_for_body276[i0] -> MemRef_A[p_0] };`.
