# Research: sources/llvm-project/polly/test/ScopInfo/phi_scalar_simple_1.ll
## Purpose
Validates Polly ScopInfo behavior for phi/scalar dependency modeling in `@jd`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: The assumed context should be empty since the <nsw> flags on the IV increments already guarantee that there is no wrap in the loop trip count.

## Important APIs/Data Structures
- Defined IR function(s): `@jd(ptr noalias %A, i32 %x, i32 %N)`.
- Important printed memory objects: `MemRef_x_addr_0__phi`, `MemRef_x_addr_0`, `MemRef_x_addr_1__phi`, `MemRef_x_addr_1`, `MemRef_x_addr_1_lcssa__phi`, `MemRef_A`, `MemRef_x_addr_1_lcssa`.
- Important printed statements: `Stmt_for_cond`, `Stmt_for_body`, `Stmt_for_cond1`, `Stmt_for_inc`, `Stmt_for_end`, `Stmt_for_inc4`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc4`, `for.end6`.
- Instruction mix relevant to ScopInfo: 5 phi, 1 getelementptr, 1 load, 0 store, 0 call, 0 srem, 0 zext, 1 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 1]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@jd`.
- The printed memory model exposes `MemRef_x_addr_0__phi`, `MemRef_x_addr_0`, `MemRef_x_addr_1__phi`, `MemRef_x_addr_1`, `MemRef_x_addr_1_lcssa__phi`, `MemRef_A`, `MemRef_x_addr_1_lcssa` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_cond`, `Stmt_for_body`, `Stmt_for_cond1`, `Stmt_for_inc`, `Stmt_for_end`, `Stmt_for_inc4`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 62 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[N] -> {  :  }`; `Statements {`; `Stmt_for_cond`; `Domain :=`; `[N] -> { Stmt_for_cond[i0] : 0 <= i0 < N; Stmt_for_cond[0] : N <= 0 };`.
