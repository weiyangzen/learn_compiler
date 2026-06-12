# Research: sources/llvm-project/polly/test/ScopInfo/non-affine-region-phi.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation, phi/scalar dependency modeling in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify there is a phi in the non-affine region but it is not represented in the SCoP as all operands as well as the uses are inside the region too. void f(int *A) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A)`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb5`, `bb7`, `bb11`, `bb13`, `bb14`, `bb15`.
- Instruction mix relevant to ScopInfo: 4 phi, 3 getelementptr, 2 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-allow-nonaffine`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -S < %s 2>&1 | FileCheck %s --check-prefix=CODE` | `RUN: opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 9 FileCheck directive lines. Representative expectations: `bb11:`; `%x.0 = phi i32`; `[Scalar: 1]`; `[Scalar: 0]`; `[Scalar: 1]`; `[Scalar: 0]`.
