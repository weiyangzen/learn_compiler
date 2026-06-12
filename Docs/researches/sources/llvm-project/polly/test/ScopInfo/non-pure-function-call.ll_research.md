# Research: sources/llvm-project/polly/test/ScopInfo/non-pure-function-call.ll
## Purpose
Validates Polly ScopInfo behavior for call/mod-ref interaction inside or near the SCoP, side-effecting call constraints in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void g(void); void f(int *A, int N) { for (int i = 0; i < N; i++) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %N)`.
- Declared callable dependency/dependencies: `@g`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 1 load, 1 store, 1 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Invalid Context:`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@g`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.

## Risks
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 4 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[N] -> {  :  }`; `Invalid Context:`; `[N] -> {  : N >= 102 }`.
