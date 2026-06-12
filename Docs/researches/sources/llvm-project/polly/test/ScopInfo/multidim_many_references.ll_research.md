# Research: sources/llvm-project/polly/test/ScopInfo/multidim_many_references.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, phi/scalar dependency modeling in `@jacobi`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: typedef struct Mat { float* data; long rows;

## Important APIs/Data Structures
- Defined IR function(s): `@jacobi(i64 %nn, ptr %a1, ptr %a2, ptr %a3, ptr %a4, ptr %a5, ptr %a6, ptr %a7, ptr %a8, ptr %a9, ptr %a10, ptr %a11, ptr %a12, ptr %a13, ptr %a14, ptr %a15, ptr %a16, ptr %a17, ptr %a18, ptr %a19)`.
- Type definitions: `%struct.Mat = type { ptr, i64, i64, i64 }`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `entry.split`, `for.n`, `for.i`, `for.j`, `for.body.k`, `for.inc.j`, `for.inc.i`, `for.inc.n`, `exit`.
- Instruction mix relevant to ScopInfo: 4 phi, 58 getelementptr, 76 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@jacobi`.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-ignore-aliasing -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-ignore-aliasing -disable-output < %s 2>&1 | FileCheck %s`.
- There are 37 FileCheck directive lines. Representative expectations: `Assumed Context:`; `a2_cols >= -1 + a1_cols`; `a2_deps >= -1 + a1_deps`; `a3_cols >= -1 + a1_cols`; `a3_deps >= -1 + a1_deps`; `a4_cols >= -1 + a1_cols`.
