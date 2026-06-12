# Research: sources/llvm-project/polly/test/ScopInfo/non-precise-inv-load-5.ll
## Purpose
Validates Polly ScopInfo behavior for invariant-load hoisting and precision in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify we do not hoist I[c] without execution context because it is executed in a statement with an invalid domain and it depends on a parameter that was specialized by the domain.

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i8 zeroext %c)`.
- Important printed memory objects: `MemRef_I`.
- Important printed statements: `Stmt_if_then`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 2 getelementptr, 3 load, 2 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_I` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_if_then`, tying CFG blocks to Polly schedule domains.

## Risks
- Overly precise or imprecise invariant-load modeling can make Polly either reject legal cases or accept unsafe hoists.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`.
- There are 8 FileCheck directive lines. Representative expectations: `Invariant Accesses: {`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `[c] -> { Stmt_if_then[i0] -> MemRef_I[-129] };`; `Execution Context: [c] -> {  : false }`; `}`; `Stmt_if_then`.
