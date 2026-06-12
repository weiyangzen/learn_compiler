# Research: sources/llvm-project/polly/test/ScopInfo/phi_after_error_block.ll
## Purpose
Validates Polly ScopInfo behavior for call/mod-ref interaction inside or near the SCoP, phi/scalar dependency modeling in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes.

## Important APIs/Data Structures
- Defined IR function(s): `@foo(ptr %A, i64 %p)`.
- Declared callable dependency/dependencies: `@bar`.
- Important printed memory objects: `MemRef_phi__phi`, `MemRef_A`.
- Important printed statements: `Stmt_ok`, `Stmt_merge`, `Stmt_loop`.

## Control Flow
- Control labels show the modeled region shape: `loop`, `exit`.
- Instruction mix relevant to ScopInfo: 4 phi, 0 getelementptr, 0 load, 2 store, 1 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `MustWriteAccess :=	[Reduction Type: NONE] [Scalar: 1]`; `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@bar`.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_phi__phi`, `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_ok`, `Stmt_merge`, `Stmt_loop`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 25 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_ok`; `Domain :=`; `[p] -> { Stmt_ok[] : p > 0 };`; `Schedule :=`; `[p] -> { Stmt_ok[] -> [0, 0] };`.
