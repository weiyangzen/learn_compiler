# Research: sources/llvm-project/polly/test/JSONExporter/ImportAccesses/ImportAccesses-Not-enough-MemAcc.ll

## Purpose
This LLVM IR regression drives Polly's JSON exporter/importer around json access import validation for `ImportAccesses-Not-enough-MemAcc`. The file supplies a small SCoP and expects the import path to accept or reject a specific JSON shape without crashing or silently mutating the wrong object.
Source comments expose the intended high-level case: `void ia4(int *A, long n) {` `for (long i = 0; i < 2 * n; i++)` `for (long i = 0; i < 2 * n; i++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @ia4(ptr %A, i32 %n) {`
- Principal IR values include `%A`, `%n`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `S0`, `for.inc`, `for.end`, `for.cond2`, `for.body5`....
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 10 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<import-jscop;ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly JSON export/import handling for SCoP arrays, accesses, context, or schedules; the IR provides the SCoP while the run line supplies the imported JSON contract.
- The `import-jscop` stage means expected behavior also depends on an external schedule description referenced by the lit substitution, though this report only uses this source file.

## Risks
- Main risk is accepting malformed JSON or reporting the wrong diagnostic, which would make SCoP import failures hard to debug.
- The test validates stderr diagnostics, so wording and debug-location stability matter.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: not --crash opt %loadNPMPolly '-passes=polly-custom<import-jscop;ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s 2>&1 >/dev/null | FileCheck %s`
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: The number of memory accesses in the JSop file and the number of memory accesses differ for index 0.`.
