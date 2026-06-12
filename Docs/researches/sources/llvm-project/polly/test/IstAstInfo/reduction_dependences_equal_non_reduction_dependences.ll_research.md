# Research: sources/llvm-project/polly/test/IstAstInfo/reduction_dependences_equal_non_reduction_dependences.ll

## Purpose
This IstAstInfo regression verifies alias-aware runtime condition generation for `reduction_dependences_equal_non_reduction_dependences`. It checks how Polly's AST printer combines SCoP domain guards with memory-disjointness predicates under selected alias-analysis pipelines.
Source comments expose the intended high-level case: `This loopnest contains a reduction which imposes the same dependences as the` `void AandSum(int *restrict sum, int *restrict A) {` `for (int i = 0; i < 1024; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @AandSum(ptr noalias %sum, ptr noalias %A) {`
- Principal IR values include `%A`, `%sum`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 4 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 4 load(s) and 3 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`.
- Alias-analysis configuration is part of the checked behavior: `basic-aa`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is under-constraining runtime alias checks and optimizing overlapping memory ranges, or over-constraining them and falling back to original code unnecessarily.
- Negative checks are important here; adding an unexpected pragma, schedule node, or diagnostic would be a regression.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 3 relevant directive(s); representative expectations: `CHECK: #pragma minimal dependence distance: 1` / `CHECK-NOT: pragma` / `CHECK-NOT: reduction`.
