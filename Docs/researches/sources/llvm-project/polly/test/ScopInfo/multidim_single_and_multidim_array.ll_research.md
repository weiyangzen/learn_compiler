# Research: sources/llvm-project/polly/test/ScopInfo/multidim_single_and_multidim_array.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, non-affine region representation in `@single-and-multi-dimensional-array`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void single-and-multi-dimensional-array(long n,float X[n][n]) { for (long i1 = 0; i1 < n; i1++) X[i1][0] = 1;

## Important APIs/Data Structures
- Defined IR function(s): `@single-and-multi-dimensional-array(i64 %n, ptr %X)`.
- Important printed memory objects: `MemRef_X`.
- Important printed statements: `Stmt_for_i_1`, `Stmt_for_i_2`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.i.1`, `for.i.2`, `exit`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 0 load, 2 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-allow-nonaffine`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@single-and-multi-dimensional-array`.
- The printed memory model exposes `MemRef_X` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_i_1`, `Stmt_for_i_2`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-delinearize=false -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-delinearize=false -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s --check-prefix=NONAFFINE` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=DELIN` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s --check-prefix=DELIN` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-delinearize=false -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-delinearize=false -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s --check-prefix=NONAFFINE` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=DELIN` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s --check-prefix=DELIN`.
- There are 1 FileCheck directive lines. Representative expectations: `Stmt_for_i_1`.
