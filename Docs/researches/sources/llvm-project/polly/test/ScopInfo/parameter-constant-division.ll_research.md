# Research: sources/llvm-project/polly/test/ScopInfo/parameter-constant-division.ll
## Purpose
Validates Polly ScopInfo behavior for signed-remainder expressions in subscripts or parameters, parameter extraction and affine expression printing in `@dpb_split_field`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: ModuleID = 'bugpoint-reduced-simplified.bc' Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Defined IR function(s): `@dpb_split_field(ptr %fs)`.
- Type definitions: `%struct.frame_store = type { i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, ptr, ptr, ptr }`; `%struct.picture = type { i32, i32, i32, i32, i32, i32, [6 x [33 x i64]], [6 x [33 x i64]], [6 x [33 x i64]], [6 x [33 x i64]], i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, i32, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, ptr, i32, i32, i32, i32, i32, i32, i32 }`.
- Important printed memory objects: `MemRef_tmp0`, `MemRef_fs`, `MemRef_tmp8`, `MemRef_tmp3`, `MemRef_tmp5`.
- Important printed statements: `Stmt_land_lhs_true563`, `Stmt_if_then570`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond538.preheader.lr.ph`, `for.cond538.preheader`, `for.inc912`, `for.cond1392.preheader`.
- Instruction mix relevant to ScopInfo: 2 phi, 11 getelementptr, 11 load, 2 store, 0 call, 1 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@dpb_split_field`.
- The printed memory model exposes `MemRef_tmp0`, `MemRef_fs`, `MemRef_tmp8`, `MemRef_tmp3`, `MemRef_tmp5` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_land_lhs_true563`, `Stmt_if_then570`, tying CFG blocks to Polly schedule domains.

## Risks
- Signed remainder expressions require conservative affine approximations; changing them can alter domains or access relations.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`.
- There are 23 FileCheck directive lines. Representative expectations: `Invariant Accesses: {`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `{ Stmt_land_lhs_true563[] -> MemRef_tmp0[809] };`; `Execution Context: {  :  }`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `{ Stmt_if_then570[] -> MemRef_fs[5] };`.
