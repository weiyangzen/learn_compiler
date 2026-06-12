# Research: sources/llvm-project/polly/test/ScopInfo/not-a-reduction.ll
## Purpose
Ensures a vector-multiply-like store pattern is classified by Polly as a real reduction rather than being mistaken for an ordinary non-reduction access. Source comment signal: Match any reduction type except "[Reduction Type: NONE]"

## Important APIs/Data Structures
- Defined IR function(s): `@vector_multiply()`.

## Control Flow
- Control labels show the modeled region shape: `bb3`, `bb4`, `bb7`, `bb8`.
- Instruction mix relevant to ScopInfo: 1 phi, 3 getelementptr, 2 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@vector_multiply`.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | not FileCheck %s`.
- There are 1 FileCheck directive lines. Representative expectations: `[Reduction Type: {{[^N].*}}]`.
