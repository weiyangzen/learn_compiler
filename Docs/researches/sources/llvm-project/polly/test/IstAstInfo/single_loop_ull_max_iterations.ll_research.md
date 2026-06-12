# Research: sources/llvm-project/polly/test/IstAstInfo/single_loop_ull_max_iterations.ll

## Purpose
This regression records Polly behavior for `single_loop_ull_max_iterations` using a compact LLVM IR loop nest and FileCheck expectations.
Source comments expose the intended high-level case: `int main () {` `A[0] = 0;` `for (i = 0; i < ULLONG_MAX; i++)`.

## Important APIs/Data Structures
- Entry function(s): `define i32 @main() nounwind {`
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`, `if.then`, `if.else`, `return`.
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 7 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 2 store(s) form the dependence/access pattern under test.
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
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK:for (c2=0;`.
