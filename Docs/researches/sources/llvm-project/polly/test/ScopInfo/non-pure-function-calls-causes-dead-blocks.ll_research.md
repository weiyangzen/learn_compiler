# Research: sources/llvm-project/polly/test/ScopInfo/non-pure-function-calls-causes-dead-blocks.ll
## Purpose
Validates Polly ScopInfo behavior for call/mod-ref interaction inside or near the SCoP, side-effecting call constraints in `@kernel`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Error blocks are skipped during SCoP detection. We skip them during SCoP formation too as they might contain instructions we can not handle. However statements / basic blocks that follow error blocks are modeled.

## Important APIs/Data Structures
- Defined IR function(s): `@kernel(ptr %A, ptr %B, i32 %timeit, i32 %N)`.
- Declared callable dependency/dependencies: `@timer_start`, `@timer_stop`.
- Important printed statements: `Stmt_if_then_split`, `Stmt_for_body`, `Stmt_for_body_9`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `entry.split`, `for.cond.pre`, `for.cond`, `for.body`, `for.inc`, `for.end`, `for.cond.7`, `for.body.9`, `for.inc.15`, `for.end.17`.
- Instruction mix relevant to ScopInfo: 2 phi, 4 getelementptr, 4 load, 3 store, 5 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Invalid Context:`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@timer_start`, `@timer_stop`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@kernel`.
- The checked statement identifiers include `Stmt_if_then_split`, `Stmt_for_body`, `Stmt_for_body_9`, tying CFG blocks to Polly schedule domains.

## Risks
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 10 FileCheck directive lines. Representative expectations: `Region: %entry.split---%if.end.20`; `Assumed Context:`; `[timeit, N] -> { : }`; `Invalid Context:`; `[timeit, N] -> { : timeit < 0 or timeit > 0 }`; `Statements {`.
