# Research: sources/llvm-project/polly/test/IstAstInfo/domain_bounded_only_with_context.ll

## Purpose
This regression records Polly behavior for `domain_bounded_only_with_context` using a compact LLVM IR loop nest and FileCheck expectations.

## Important APIs/Data Structures
- Entry function(s): `define void @zot(ptr %A, i32 %arg) {`
- Principal IR values include `%A`, `%arg`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `bb`, `cond`, `preheader`, `loop`, `side`, `exit`, `ret`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 6 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 3 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is silent drift in Polly analysis output that FileCheck would otherwise pin down.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 12 relevant directive(s); representative expectations: `CHECK: {` / `CHECK-NEXT: if (p <= -1 || p >= 1)` / `CHECK-NEXT: Stmt_preheader();` / `CHECK-NEXT: for (int c0 = 0; c0 < 2 * p; c0 += 1)`.
