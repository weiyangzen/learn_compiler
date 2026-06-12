# Research: sources/llvm-project/polly/test/IstAstInfo/reduction_modulo_schedule_multiple_dimensions_4.ll

## Purpose
This IstAstInfo regression verifies reduction recognition and parallel/SIMD annotation for `reduction_modulo_schedule_multiple_dimensions_4`. It checks whether Polly emits reduction clauses at the correct loop levels after the original or imported schedule.
Source comments expose the intended high-level case: `Verify that the outer dimension doesn't carry reduction dependences` `void rmsmd4(int *A, long n) {` `for (long i = 0; i < 2 * n; i++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @rmsmd4(ptr %A, i32 %n) {`
- Principal IR values include `%A`, `%n`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc4`....
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 8 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<import-jscop;ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.
- The `import-jscop` stage means expected behavior also depends on an external schedule description referenced by the lit substitution, though this report only uses this source file.

## Risks
- Main risk is marking a non-reduction dependence as parallel/reduction-safe, or losing a valid reduction clause after schedule transformations.
- Negative checks are important here; adding an unexpected pragma, schedule node, or diagnostic would be a regression.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<import-jscop;ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 11 relevant directive(s); representative expectations: `CHECK-NOT:#pragma known-parallel reduction` / `CHECK: #pragma known-parallel` / `CHECK: for (int c1 = 0; c1 < 2 * n; c1 += 1)` / `CHECK: #pragma simd reduction`.
