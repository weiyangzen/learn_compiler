# Research: sources/llvm-project/polly/test/ScopInfo/multidim_srem.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, signed-remainder expressions in subscripts or parameters, phi/scalar dependency modeling in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void foo(long n, float A[][n][n]) { for (long i = 0; i < 200; i++) for (long j = 0; j < n; j++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i64 %n, ptr %A)`.
- Declared callable dependency/dependencies: `@llvm.lifetime.start`, `@llvm.lifetime.end`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_body_8`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `entry.split`, `for.cond.1.preheader`, `for.cond.5.preheader.lr.ph`, `for.cond.5.preheader`, `for.body.8.lr.ph`, `for.body.8`, `for.cond.5.for.inc.11_crit_edge`, `for.inc.11`, `for.cond.1.for.inc.14_crit_edge`, `for.inc.14`, `for.end.16`.
- Instruction mix relevant to ScopInfo: 3 phi, 3 getelementptr, 1 load, 1 store, 0 call, 1 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@llvm.lifetime.start`, `@llvm.lifetime.end`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body_8`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.
- Signed remainder expressions require conservative affine approximations; changing them can alter domains or access relations.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 11 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_for_body_8`; `Domain :=`; `[n] -> { Stmt_for_body_8[i0, i1, i2] : 0 <= i0 <= 199 and 0 <= i1 < n and 0 <= i2 < n };`; `Schedule :=`; `[n] -> { Stmt_for_body_8[i0, i1, i2] -> [i0, i1, i2] };`.
