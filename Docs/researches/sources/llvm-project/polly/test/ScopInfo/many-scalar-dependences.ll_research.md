# Research: sources/llvm-project/polly/test/ScopInfo/many-scalar-dependences.ll
## Purpose
stress-tests scalar dependence extraction for many values crossing statement boundaries. The file comments add: void f(float a[100][100]) {
Additional source notes captured from the test comments:
- float x;
- for (int i = 0; i < 100; i++) {
- for (int j = 0; j < 100; j++) {
- for (int k = 0; k < 100; k++) {

## Important APIs/Data Structures
- IR entry points: `@f(ptr %a)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb5`, `Stmt_bb6`, `Stmt_bb7`, `Stmt_bb8`, `Stmt_bb9`, `Stmt_bb10`, `Stmt_bb11`, `Stmt_bb12`, `Stmt_bb16`, `Stmt_bb19`, `... 3 more`, memory references `MemRef_x_0__phi`, `MemRef_x_0`, `MemRef_x_1__phi`, `MemRef_x_1`, `MemRef_x_1_lcssa__phi`, `MemRef_x_2__phi`, `MemRef_x_2`, `MemRef_x_2_lcssa__phi`, `MemRef_x_3__phi`, `MemRef_a`, `... 3 more`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 1 loads, 1 stores, 0 calls, 9 phi nodes, and 14 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb5`, `bb6`, `bb7`, `bb8`, `bb9`, `bb10`, `bb11`, `bb12`, `bb16`, `bb19`, `bb20`, `bb21`, `bb22`, `... 1 more`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-polly-stmt-granularity=bb`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.

## Risks
- This file is partly a scalability guard; seemingly harmless algorithmic changes can reintroduce long compile times.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_bb5`
  - `Domain :=`
  - `{ Stmt_bb5[i0] : 0 <= i0 <= 100 };`
  - `Schedule :=`
  - `{ Stmt_bb5[i0] -> [i0, 0, 0, 0, 0, 0] };`
  - `... 69 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
