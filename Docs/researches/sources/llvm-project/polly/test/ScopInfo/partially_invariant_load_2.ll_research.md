# Research: sources/llvm-project/polly/test/ScopInfo/partially_invariant_load_2.ll
## Purpose
Validates Polly ScopInfo behavior for invariant-load hoisting and precision in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Check that we do not try to preload *I and assume p != 42. void f(int *A, int *I, int N, int p, int q) { for (int i = 0; i < N; i++) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, ptr %I, i32 %N, i32 %p, i32 %q)`.
- Important printed statements: `Stmt_if_then__TO__if_end`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 2 getelementptr, 4 load, 3 store, 0 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Invalid Context:`; `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The checked statement identifiers include `Stmt_if_then__TO__if_end`, tying CFG blocks to Polly schedule domains.

## Risks
- Overly precise or imprecise invariant-load modeling can make Polly either reject legal cases or accept unsafe hoists.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`.
- There are 7 FileCheck directive lines. Representative expectations: `Invariant Accesses: {`; `}`; `Invalid Context:`; `[N, p] -> {  : false }`; `Stmt_if_then__TO__if_end`; `Domain :=`.
