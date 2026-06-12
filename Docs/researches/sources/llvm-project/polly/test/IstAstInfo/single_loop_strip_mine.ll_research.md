# Research: sources/llvm-project/polly/test/IstAstInfo/single_loop_strip_mine.ll

## Purpose
This IstAstInfo regression verifies alias-aware runtime condition generation for `single_loop_strip_mine`. It checks how Polly's AST printer combines SCoP domain guards with memory-disjointness predicates under selected alias-analysis pipelines.
Source comments expose the intended high-level case: `for (i = 0; i < 1024; i++)` `A[i] = B[i];`.

## Important APIs/Data Structures
- Entry function(s): `define void @single_loop_strip_mine(ptr noalias %A, ptr noalias %B) {`
- Principal IR values include `%A`, `%B`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.end`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 3 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`, `polly-custom<import-jscop;ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-ast-print-accesses`, `-polly-print-ast`.
- Alias-analysis configuration is part of the checked behavior: `basic-aa`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.
- The `import-jscop` stage means expected behavior also depends on an external schedule description referenced by the lit substitution, though this report only uses this source file.

## Risks
- Main risk is under-constraining runtime alias checks and optimizing overlapping memory ranges, or over-constraining them and falling back to original code unnecessarily.

## Test/Build Signals
- `RUN:` coverage: 2 command(s).
- `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa -polly-ast-print-accesses -polly-ast-detect-parallel '-passes=polly-custom<import-jscop;ast>' -polly-print-ast -disable-output < %s | FileCheck %s -check-prefix=CHECK-VECTOR`
- `FileCheck` signal count: 10 relevant directive(s); representative expectations: `CHECK: for (int c0 = 0; c0 <= 1023; c0 += 1)` / `CHECK: Stmt_for_body(c0);` / `CHECK-VECTOR: #pragma known-parallel` / `CHECK-VECTOR: for (int c0 = 0; c0 <= 1023; c0 += 4)`.
