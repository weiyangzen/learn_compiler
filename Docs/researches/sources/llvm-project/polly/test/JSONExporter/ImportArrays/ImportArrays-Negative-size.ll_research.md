# Research: sources/llvm-project/polly/test/JSONExporter/ImportArrays/ImportArrays-Negative-size.ll

## Purpose
This LLVM IR regression drives Polly's JSON exporter/importer around json array import validation for `ImportArrays-Negative-size`. The file supplies a small SCoP and expects the import path to accept or reject a specific JSON shape without crashing or silently mutating the wrong object.
Source comments expose the intended high-level case: `void ImportArray_Negative_size(double beta, double A[Ni][Nk], double B[Ni][Nj]) {` `int i,j,k;` `for (i = 0; i < Ni; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @ImportArrays_Negative_Size(double %beta, ptr nocapture readonly %A, ptr nocapture %B) local_unnamed_addr {`
- Principal IR values include `%A`, `%B`, `%beta`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond1.preheader`, `for.cond4.preheader`, `for.body6`, `for.inc13`, `for.inc16`, `for.end18`.
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 6 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 4 load(s) and 4 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<import-jscop>`.
- Notable Polly options: `-polly-import-jscop-postfix=transformed`, `-polly-stmt-granularity=bb`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly JSON export/import handling for SCoP arrays, accesses, context, or schedules; the IR provides the SCoP while the run line supplies the imported JSON contract.
- The `import-jscop` stage means expected behavior also depends on an external schedule description referenced by the lit substitution, though this report only uses this source file.

## Risks
- Main risk is accepting malformed JSON or reporting the wrong diagnostic, which would make SCoP import failures hard to debug.
- The test validates stderr diagnostics, so wording and debug-location stability matter.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: not --crash opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<import-jscop>' -polly-import-jscop-postfix=transformed -disable-output < %s 2>&1 | FileCheck %s`
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: The size at index 0 is =< 0.`.
