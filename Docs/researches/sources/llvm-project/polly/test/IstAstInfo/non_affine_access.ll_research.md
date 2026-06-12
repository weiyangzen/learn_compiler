# Research: sources/llvm-project/polly/test/IstAstInfo/non_affine_access.ll

## Purpose
This IstAstInfo regression verifies non-affine memory access printing for `non_affine_access` with non-affine handling enabled. The important signal is that Polly preserves an unknown subscript as `MemRef_A[*]` rather than inventing an affine relation.
Source comments expose the intended high-level case: `void non_affine_access(float A[]) {` `for (long i = 0; i < 1024; i++)` `A[i * i] = 1;`.

## Important APIs/Data Structures
- Entry function(s): `define void @non_affine_access(ptr %A) {`
- Principal IR values include `%A`.
- The test carries 8 metadata/debug node(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `bb`, `bb1`, `bb2`, `bb3`, `bb6`, `bb8`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-allow-nonaffine`, `-polly-ast-print-accesses`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is silent drift in Polly analysis output that FileCheck would otherwise pin down.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-print-accesses -polly-allow-nonaffine -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 4 relevant directive(s); representative expectations: `CHECK: for (int c0 = 0; c0 <= 1023; c0 += 1)` / `CHECK: Stmt_bb3(` / `CHECK: /* write */ MemRef_A[*]` / `CHECK: );`.
