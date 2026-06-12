# Research: sources/llvm-project/polly/test/ScopInfo/non-affine-region-with-loop-2.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation, phi/scalar dependency modeling in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes.

## Important APIs/Data Structures
- Defined IR function(s): `@foo(ptr %A, i64 %p)`.
- Important printed statements: `Stmt_loop3`, `Stmt_loop2__TO__loop`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `loop`, `loop3`, `loop2`, `cond`, `exit`.
- Instruction mix relevant to ScopInfo: 4 phi, 0 getelementptr, 0 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `Domain :=`; `Schedule :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-polly-allow-nonaffine-loops`, `-polly-allow-nonaffine`, `-polly-print-detect`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The checked statement identifiers include `Stmt_loop3`, `Stmt_loop2__TO__loop`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-allow-nonaffine-loops '-passes=polly-custom<detect>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 10 FileCheck directive lines. Representative expectations: `Stmt_loop3`; `Domain :=`; `[indvar] -> { Stmt_loop3[0] : indvar >= 101 or indvar <= 99 };`; `Schedule :=`; `[indvar] -> { Stmt_loop3[i0] -> [0, 0] : indvar >= 101 or indvar <= 99 };`; `Stmt_loop2__TO__loop`.
