# Research: sources/llvm-project/polly/test/ScopInfo/intra-non-affine-stmt-phi-node.ll
## Purpose
regresses PHI handling inside a non-affine statement region.

## Important APIs/Data Structures
- IR entry points: `@foo(ptr %A, i1 %cond0, i1 %cond1)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_loop__TO__backedge`, `Stmt_backedge`, memory references `MemRef_merge__phi`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, stores.
- Operation counts in the source IR: 0 loads, 1 stores, 0 calls, 2 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `loop`, `branch1`, `branch2`, `backedge`, `exit`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_loop__TO__backedge`
  - `Domain :=`
  - `{ Stmt_loop__TO__backedge[i0] : 0 <= i0 <= 100 };`
  - `Schedule :=`
  - `{ Stmt_loop__TO__backedge[i0] -> [i0, 0] };`
  - `... 10 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
