# Research: sources/llvm-project/polly/test/ScopInfo/opaque-struct.ll
## Purpose
Exercises SCoPInfo on IR using opaque pointer/struct-style access so the pass does not depend on typed struct definitions being available. Source comment signal: Check that we do not crash with unsized (opaque) types. Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Defined IR function(s): `@columnMem(ptr %pStmt)`.
- Type definitions: `%struct.s3 = type opaque`; `%struct.stmt = type opaque`.

## Control Flow
- Control labels show the modeled region shape: `entry`.
- Instruction mix relevant to ScopInfo: 0 phi, 0 getelementptr, 1 load, 0 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@columnMem`.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`.
- No `CHECK:` directives are present; successful parsing/building of the test IR is the observable signal if this file is run by lit.
