# Research: sources/llvm-project/polly/test/ScopInfo/multidim_gep_pointercast.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, pointer casts around memory accesses in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: The load access to A has a pointer-bitcast to another elements size before the GetElementPtr. Verify that we do not the GEP delinearization because it mismatches with the size of the loaded element type.

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %N, i32 %P)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_body`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 3 getelementptr, 2 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 1 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 14 FileCheck directive lines. Representative expectations: `Arrays {`; `<4 x i16> MemRef_A[*]; // Element size 8`; `}`; `Statements {`; `Stmt_for_body`; `Domain :=`.
