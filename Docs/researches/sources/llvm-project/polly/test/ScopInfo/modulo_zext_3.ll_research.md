# Research: sources/llvm-project/polly/test/ScopInfo/modulo_zext_3.ll
## Purpose
Validates Polly ScopInfo behavior for zero-extension bounds and overflow assumptions in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void f(long *A, long N) { long K = /* 2^32 */ 4294967296; for (long i = 0; i < N; i++) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i64 %N)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_body`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 1 load, 1 store, 0 call, 0 srem, 1 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Invalid Context:`; `Domain :=`; `Schedule :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body`, tying CFG blocks to Polly schedule domains.

## Risks
- Zero-extension width assumptions can introduce overflow-sensitive invalid contexts.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 16 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[N] -> {  :  }`; `Invalid Context:`; `[N] -> {  : N >= 4294967297 }`; `p0: %N`; `Statements {`.
