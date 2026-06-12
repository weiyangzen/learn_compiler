# Research: sources/llvm-project/polly/test/ScopInfo/intra_and_inter_bb_scalar_dep.ll
## Purpose
checks scalar dependences that flow between separate basic-block statements. The file comments add: void f(long A[], int N, int *init_ptr) {
Additional source notes captured from the test comments:
- long i, j;
- for (i = 0; i < N; ++i) {
- init = *init_ptr;
- init2 = *init_ptr;

## Important APIs/Data Structures
- IR entry points: `@f(ptr noalias %A, i64 %N, ptr noalias %init_ptr)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_j`, memory references `MemRef_init_ptr`, `MemRef_init`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 3 loads, 1 stores, 0 calls, 2 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.i`, `entry.next`, `for.j`, `for.i.end`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-aa-pipeline=basic-aa`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-polly-invariant-load-hoisting=true`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses: {`
  - `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`
  - `[N] -> { Stmt_for_j[i0, i1] -> MemRef_init_ptr[0] };`
  - `Execution Context: [N] -> {  :  N > 0 }`
  - `}`
  - `Statements {`
  - `... 9 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
