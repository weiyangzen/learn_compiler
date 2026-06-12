# Research: sources/llvm-project/polly/test/ScheduleOptimizer/mat_mul_pattern_data_layout_2.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `mat_mul_pattern_data_layout_2`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.
Source comments expose the intended high-level case: `for (i = 0; i < _PB_NI; i++)` `for (j = 0; j < _PB_NJ; j++)` `for (k = 0; k < _PB_NK; ++k)`.

## Important APIs/Data Structures
- Entry function(s): `define internal void @kernel_gemm(i32 %arg, i32 %arg1, i32 %arg2, double %arg3, double %arg4, ptr %arg5, ptr %arg6, ptr %arg7) #0 {`
- Principal IR values include `%arg`, `%arg1`, `%arg2`, `%arg3`, `%arg4`, `%arg5`, `%arg6`, `%arg7`.
- The test carries 1 attribute group(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `bb`, `bb8`, `bb9`, `Copy_0`, `bb26`, `bb29`, `bb32`.
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 6 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 4 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-pattern-matching-based-opts=true`, `-polly-print-ast`, `-polly-target-1st-cache-level-associativity=8`, `-polly-target-1st-cache-level-size=32768`, `-polly-target-2nd-cache-level-associativity=8`, `-polly-target-2nd-cache-level-size=262144`, `-polly-target-latency-vector-fma=8`, `-polly-target-throughput-vector-fma=1`, `-polly-target-vector-register-bitwidth=256`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-vector-fma=8 -polly-target-1st-cache-level-associativity=8 -polly-target-2nd-cache-level-associativity=8...`
- `FileCheck` signal count: 64 relevant directive(s); representative expectations: `CHECK-LABEL: :: isl ast :: kernel_gemm :: %bb8---%bb32` / `CHECK: {` / `CHECK-NEXT: // 1st level tiling - Tiles` / `CHECK-NEXT: for (int c0 = 0; c0 <= 32; c0 += 1)`.
