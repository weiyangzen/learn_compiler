# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_scalar_dep.ll
## Purpose
covers scalar dependences introduced by invariant loads. The file comments add: void f(int *restrict A, int *restrict B) {
Additional source notes captured from the test comments:
- for (int i = 0; i < 1024; i++)
- auto tmp = *B;
- // Split BB
- A[i] = tmp;

## Important APIs/Data Structures
- IR entry points: `@f(ptr noalias %A, ptr noalias %B)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb2`, memory references `MemRef_B`, `MemRef_tmp`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 2 loads, 1 stores, 0 calls, 1 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb1`, `bb2`, `bb2b`, `bb4`, `bb5`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled, unprofitable SCoPs are still processed.
- Notable options: `-polly-process-unprofitable`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -polly-process-unprofitable '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses:`
  - `ReadAccess := [Reduction Type: NONE] [Scalar: 0]`
  - `{ Stmt_bb2[i0] -> MemRef_B[0] };`
  - `MustWriteAccess := [Reduction Type: NONE] [Scalar: 1]`
  - `{ Stmt_bb2[i0] -> MemRef_tmp[] };`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
