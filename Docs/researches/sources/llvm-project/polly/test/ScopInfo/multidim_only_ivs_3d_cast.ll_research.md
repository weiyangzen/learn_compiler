# Research: sources/llvm-project/polly/test/ScopInfo/multidim_only_ivs_3d_cast.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, phi/scalar dependency modeling, zero-extension bounds and overflow assumptions in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void foo(int n, int m, int o, double A[n][m][o]) { for (int i = 0; i < n; i++) for (int j = 0; j < m; j++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i32 %n, i32 %m, i32 %o, ptr %A)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_k`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.i`, `for.j`, `for.k`, `for.k.inc`, `for.j.inc`, `for.i.inc`.
- Instruction mix relevant to ScopInfo: 3 phi, 1 getelementptr, 0 load, 1 store, 0 call, 0 srem, 4 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Invalid Context:`; `Domain :=`; `Schedule :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_k`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.
- Zero-extension width assumptions can introduce overflow-sensitive invalid contexts.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 23 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[o, m, n] -> {  :  }`; `Invalid Context:`; `[o, m, n] -> { : o < 0 or m < 0 or n <= 0 or (m <= 0 and n > 0) or (o <= 0 and m > 0 and n > 0) }`; `p0: %o`; `p1: %m`.
