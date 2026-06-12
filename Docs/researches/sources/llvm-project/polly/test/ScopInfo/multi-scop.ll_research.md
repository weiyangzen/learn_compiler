# Research: sources/llvm-project/polly/test/ScopInfo/multi-scop.ll
## Purpose
Verifies that Polly detects two separate valid SCoP regions in one function when the IR contains two loop regions separated by control flow. Source comment signal: This test case contains two scops.

## Important APIs/Data Structures
- Defined IR function(s): `@test(i32 %l, ptr %a)`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `entry.split`, `for.body`, `for.end`, `for.body81`, `for.end170`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 0 load, 1 store, 0 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Valid Region for Scop: entry.split => for.end`; `Valid Region for Scop: for.body81 => for.end170`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-print-detect`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@test`.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 2 FileCheck directive lines. Representative expectations: `Valid Region for Scop: entry.split => for.end`; `Valid Region for Scop: for.body81 => for.end170`.
- The expected result includes explicit valid-region discovery output.
