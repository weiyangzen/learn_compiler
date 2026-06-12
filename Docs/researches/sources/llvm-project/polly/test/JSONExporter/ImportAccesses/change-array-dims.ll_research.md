# Research: sources/llvm-project/polly/test/JSONExporter/ImportAccesses/change-array-dims.ll

## Purpose
This LLVM IR regression drives Polly's JSON exporter/importer around json access import validation for `change-array-dims`. The file supplies a small SCoP and expects the import path to accept or reject a specific JSON shape without crashing or silently mutating the wrong object.

## Important APIs/Data Structures
- Entry function(s): `define void @change-array-dims(ptr noalias nonnull %A, ptr noalias nonnull %B) {`
- Principal IR values include `%A`, `%B`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `outer.preheader`, `outer.for`, `outer.inc`, `outer.exit`, `return`.
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 10 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<import-jscop>`.
- Notable Polly options: `-polly-import-jscop-postfix=transformed`, `-polly-print-import-jscop`.

## Integration Points
- Integrates with Polly JSON export/import handling for SCoP arrays, accesses, context, or schedules; the IR provides the SCoP while the run line supplies the imported JSON contract.
- The `import-jscop` stage means expected behavior also depends on an external schedule description referenced by the lit substitution, though this report only uses this source file.

## Risks
- Main risk is accepting malformed JSON or reporting the wrong diagnostic, which would make SCoP import failures hard to debug.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<import-jscop>' -polly-import-jscop-postfix=transformed -polly-print-import-jscop -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 4 relevant directive(s); representative expectations: `CHECK: Stmt_body` / `CHECK: MustWriteAccess := [Reduction Type: NONE] [Scalar: 0]` / `CHECK-NEXT: { Stmt_body[i0, i1] -> MemRef_A[4i0 + i1] };` / `CHECK-NEXT: new: { Stmt_body[i0, i1] -> MemRef_A[i0, i1] };`.
