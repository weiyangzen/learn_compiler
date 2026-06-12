# Research: sources/llvm-project/polly/test/ScopInfo/multiple-types-two-dimensional-2.ll
## Purpose
Validates Polly ScopInfo behavior for mixed element-type memory accesses in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void foo(long n, long m, char A[][m]) { for (long i = 0; i < n; i++) for (long j = 0; j < m / 4; j++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i64 %n, i64 %m, ptr %A)`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb3`, `bb6`, `bb17`, `bb19`, `bb20`, `bb22`.
- Instruction mix relevant to ScopInfo: 2 phi, 4 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-allow-differing-element-types`, `-pass-remarks-analysis=polly-scops`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.

## Risks
- Element-size normalization may regress when offsets are not divisible by the accessed type size or when non-power-of-two widths are used.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -pass-remarks-analysis=polly-scops -polly-allow-differing-element-types -disable-output < %s 2>&1 | FileCheck %s`.
- There are 1 FileCheck directive lines. Representative expectations: `Delinearization assumption:  {  : false }`.
