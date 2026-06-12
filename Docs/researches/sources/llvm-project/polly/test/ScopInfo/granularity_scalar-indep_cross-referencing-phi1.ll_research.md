# Research: sources/llvm-project/polly/test/ScopInfo/granularity_scalar-indep_cross-referencing-phi1.ll
## Purpose
validates Polly's scalar-independent statement granularity splitting for basic blocks whose operations can be represented as separate schedule points without introducing illegal scalar dependences. The file comments add: Two PHIs, cross-referencing each other. The PHI READs must be carried-out
Additional source notes captured from the test comments:
- before the PHI WRITEs to ensure that the value when entering the block is
- read.
- This means that either both PHIs have to be in the same statement, or the
- PHI WRITEs located in a statement after the PHIs.

## Important APIs/Data Structures
- IR entry points: `@func(i32 %n, ptr noalias nonnull %A)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for`, memory references `MemRef_valA__phi`, `MemRef_valB__phi`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, noalias inputs.
- Operation counts in the source IR: 0 loads, 2 stores, 0 calls, 5 phi nodes, and 3 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for`, `exit`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, scalar-independent statement granularity, instruction-list printing.
- Notable options: `-polly-stmt-granularity=scalar-indep`, `-polly-print-instructions`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.
- The main integration surface is statement splitting: later dependence analysis and scheduling rely on the emitted statement boundaries and schedule dimensions.

## Risks
- Changing statement splitting can alter scalar dependences, statement names, or schedule dimensions and silently break downstream checks.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -polly-stmt-granularity=scalar-indep -polly-print-instructions '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_for`
  - `Domain :=`
  - `[n] -> { Stmt_for[i0] : 0 <= i0 <= n; Stmt_for[0] : n < 0 };`
  - `Schedule :=`
  - `[n] -> { Stmt_for[i0] -> [i0] : i0 <= n; Stmt_for[0] -> [0] : n < 0 };`
  - `... 11 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
