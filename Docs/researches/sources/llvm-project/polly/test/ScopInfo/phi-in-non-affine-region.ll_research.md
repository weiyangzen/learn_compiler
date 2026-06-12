# Research: sources/llvm-project/polly/test/ScopInfo/phi-in-non-affine-region.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation, phi/scalar dependency modeling in `@widget`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify that 'tmp' is stored in bb1 and read by bb3, as it is needed as incoming value for the tmp11 PHI node.

## Important APIs/Data Structures
- Defined IR function(s): `@widget()`.
- Type definitions: `%struct.hoge = type { double, double, i8, i8, i8 }`.
- Important printed memory objects: `MemRef_global`, `MemRef_tmp`, `MemRef_tmp11`.
- Important printed statements: `Stmt_bb1`, `Stmt_bb3__TO__bb10`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb3`, `bb4`, `bb5`, `bb8`, `bb10`.
- Instruction mix relevant to ScopInfo: 2 phi, 0 getelementptr, 1 load, 0 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=	[Reduction Type: NONE] [Scalar: 1]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@widget`.
- The printed memory model exposes `MemRef_global`, `MemRef_tmp`, `MemRef_tmp11` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb1`, `Stmt_bb3__TO__bb10`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 18 FileCheck directive lines. Representative expectations: `Stmt_bb1`; `Domain :=`; `{ Stmt_bb1[] };`; `Schedule :=`; `{ Stmt_bb1[] -> [0] };`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`.
