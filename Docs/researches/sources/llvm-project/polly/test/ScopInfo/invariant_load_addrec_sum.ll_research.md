# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_addrec_sum.ll
## Purpose
checks invariant loads that feed add-recurrence or summed loop-bound expressions.

## Important APIs/Data Structures
- IR entry points: `@a(i32 %y, ptr nocapture %p, ptr nocapture readonly %j)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body`, `Stmt_for_body5`, memory references `MemRef_j`, `MemRef_p`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts, readonly/readnone calls.
- Operation counts in the source IR: 3 loads, 2 stores, 0 calls, 2 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `entry.split`, `for.body`, `for.body5`, `if.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled, unprofitable SCoPs are still processed.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-polly-ignore-aliasing`, `-polly-process-unprofitable`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -polly-ignore-aliasing -polly-process-unprofitable -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Region: %entry.split---%if.end`
  - `Invariant Accesses: {`
  - `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`
  - `[y, p_1_loaded_from_j] -> { Stmt_for_body[i0] -> MemRef_j[0] };`
  - `Execution Context: [y, p_1_loaded_from_j] -> { : y < 0 or y >= 0 }`
  - `}`
  - `... 3 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
