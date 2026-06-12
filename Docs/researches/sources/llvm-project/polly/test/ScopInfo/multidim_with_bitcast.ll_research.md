# Research: sources/llvm-project/polly/test/ScopInfo/multidim_with_bitcast.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, pointer casts around memory accesses in `@kernel`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify that we can look through a bitcast when delinearizing multi-dimensional arrays.

## Important APIs/Data Structures
- Defined IR function(s): `@kernel(ptr %A, ptr %B, ptr %C, ptr %D)`.
- Important printed memory objects: `MemRef_B`.
- Important printed statements: `Stmt_bb7`, `Stmt_bb17`.

## Control Flow
- Control labels show the modeled region shape: `bb4`, `bb5`, `bb6`, `bb7`, `bb16`, `bb17`, `bb21`, `bb22`.
- Instruction mix relevant to ScopInfo: 2 phi, 6 getelementptr, 3 load, 3 store, 0 call, 0 srem, 0 zext, 0 sext, 1 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@kernel`.
- The printed memory model exposes `MemRef_B` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb7`, `Stmt_bb17`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 3 FileCheck directive lines. Representative expectations: `Stmt_bb7[i0, i1] -> MemRef_B[i0, i1]`; `Stmt_bb7[i0, i1] -> MemRef_B[i0, i1]`; `Stmt_bb17[i0] -> MemRef_B[i0, 100]`.
