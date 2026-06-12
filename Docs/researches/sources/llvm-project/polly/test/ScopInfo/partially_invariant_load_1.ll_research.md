# Research: sources/llvm-project/polly/test/ScopInfo/partially_invariant_load_1.ll
## Purpose
Validates Polly ScopInfo behavior for invariant-load hoisting and precision in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: IR:       polly.preload.begin: IR-NEXT:    br i1 false, label %polly.start, label %for.cond void f(int *A, int *I, int N) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, ptr %I, i32 %N)`.
- Important printed memory objects: `MemRef_I`.
- Important printed statements: `Stmt_for_body`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 4 load, 2 store, 0 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `Invalid Context:`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_I` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body`, tying CFG blocks to Polly schedule domains.
- A secondary `polly<no-default-opts>` run acts as an integration smoke test for the broader Polly pipeline.

## Risks
- Overly precise or imprecise invariant-load modeling can make Polly either reject legal cases or accept unsafe hoists.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s 2>&1 | FileCheck %s --check-prefix=IR`.
- There are 7 FileCheck directive lines. Representative expectations: `Invariant Accesses: {`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `[N, tmp1] -> { Stmt_for_body[i0] -> MemRef_I[0] };`; `Execution Context: [N, tmp1] -> {  : N > 0 and (tmp1 >= 43 or tmp1 <= 41) }`; `}`; `Invalid Context:`.
