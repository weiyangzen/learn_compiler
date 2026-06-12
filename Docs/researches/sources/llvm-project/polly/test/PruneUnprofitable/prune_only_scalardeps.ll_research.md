# Research: sources/llvm-project/polly/test/PruneUnprofitable/prune_only_scalardeps.ll

## Purpose
This regression records Polly behavior for `prune_only_scalardeps` using a compact LLVM IR loop nest and FileCheck expectations.
Source comments expose the intended high-level case: `Skip this SCoP for having scalar dependencies between all statements,` `for (int i = 0; i < n; i += 1)` `for (int j = 0; j < m; j += 1) {`.

## Important APIs/Data Structures
- Entry function(s): `define double @func(i32 %n, i32 %m, ptr noalias nonnull %A, ptr noalias nonnull %B) {`
- Principal IR values include `%A`, `%B`, `%m`, `%n`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `outer.for`, `outer.inc`, `outer.exit`, `return`.
- Loop structure is represented by 4 `phi` node(s), typically induction variables or carried scalar values.
- There are 8 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<prune>`.
- Notable Polly options: `-polly-process-unprofitable=false`, `-polly-stmt-granularity=bb`, `-polly-unprofitable-scalar-accs=false`.

## Integration Points
- Integrates with Polly SCoP profitability pruning and scalar-dependence handling.

## Risks
- Main risk is silent drift in Polly analysis output that FileCheck would otherwise pin down.
- The test validates stderr diagnostics, so wording and debug-location stability matter.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-process-unprofitable=false -polly-unprofitable-scalar-accs=false '-passes=polly-custom<prune>' -disable-output -stats < %s 2>&1 | FileCheck -match-full-lines %s`
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: 1 polly-prune-unprofitable - Number of pruned SCoPs because it they cannot be optimized in a significant way`.
