# Research: sources/llvm-project/polly/test/ScopInfo/out-of-scop-use-in-region-entry-phi-node.ll
## Purpose
Validates Polly ScopInfo behavior for phi/scalar dependency modeling in `@hoge`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes.

## Important APIs/Data Structures
- Defined IR function(s): `@hoge()`.
- Important printed memory objects: `MemRef_tmp5`.
- Important printed statements: `Stmt_bb3`.

## Control Flow
- Control labels show the modeled region shape: `bb2`, `bb3`, `bb8`, `bb9`, `bb11`, `bb12`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 2 load, 0 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@hoge`.
- The printed memory model exposes `MemRef_tmp5` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb3`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 2 FileCheck directive lines. Representative expectations: `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`; `[p_0] -> { Stmt_bb3[] -> MemRef_tmp5[] };`.
