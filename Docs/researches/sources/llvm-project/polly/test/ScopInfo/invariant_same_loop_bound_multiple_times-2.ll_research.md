# Research: sources/llvm-project/polly/test/ScopInfo/invariant_same_loop_bound_multiple_times-2.ll
## Purpose
checks repeated use of the same invariant loop bound. The file comments add: Verify that we only have one parameter and one invariant load for all
Additional source notes captured from the test comments:
- three loads that occur in the region but actually access the same
- location. Also check that the execution context is the most generic
- one, e.g., here the universal set.
- int bounds[1];

## Important APIs/Data Structures
- IR entry points: `@foo(i32 %p)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_cond_4`, `Stmt_for_body_6`, memory references `MemRef_bounds`, `MemRef_data`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 6 loads, 1 stores, 0 calls, 3 phi nodes, and 12 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.3`, `for.cond.4`, `for.body.6`, `for.inc`, `for.end`, `for.inc.13`, `for.end.15`, `for.inc.16`, `for.end.18`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses: {`
  - `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`
  - `[bounds0l0, p] -> { Stmt_for_cond_4[i0, i1, i2] -> MemRef_bounds[0] };`
  - `Execution Context: [bounds0l0, p] -> {  :  }`
  - `}`
  - `p0: %bounds0l0`
  - `... 10 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
