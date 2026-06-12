# Research: sources/llvm-project/polly/test/IstAstInfo/simple-run-time-condition.ll

## Purpose
This IstAstInfo regression verifies runtime guard emission for `simple-run-time-condition`. It ensures Polly prints the expected context, inbounds, overflow, or alias condition before falling back to original code when the guard fails.
Source comments expose the intended high-level case: `void foo(long n, long m, int o, double A[n][m], long p, long q) {` `for (long i = 0; i < n; i++)` `for (long j = 0; j < m; j++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @foo(i64 %n, i64 %m, i64 %o, ptr %A, i64 %p, i64 %q) {`
- Principal IR values include `%A`, `%m`, `%n`, `%o`, `%p`, `%q`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `cond`, `for.i`, `for.j`, `for.j.inc`, `for.i.inc`, `for.i.1`, `for.j.1`....
- Loop structure is represented by 4 `phi` node(s), typically induction variables or carried scalar values.
- There are 10 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-precise-fold-accesses`, `-polly-precise-inbounds`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is silent drift in Polly analysis output that FileCheck would otherwise pin down.
- Large integer bounds make overflow and signedness handling especially fragile.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-precise-inbounds -polly-precise-fold-accesses -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 11 relevant directive(s); representative expectations: `CHECK: if (((o >= 1 && q <= 0 && m + q >= 0) || (o <= 0 && m + q >= 100 && q <= 100)) && 0 == ((o <= 0 && n >= 1 && m...` / `CHECK: if (o <= 0) {` / `CHECK: for (int c0 = 0; c0 < n; c0 += 1)` / `CHECK: for (int c1 = 0; c1 < m; c1 += 1)`.
