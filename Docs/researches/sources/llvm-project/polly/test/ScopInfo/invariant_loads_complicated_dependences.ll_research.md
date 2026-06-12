# Research: sources/llvm-project/polly/test/ScopInfo/invariant_loads_complicated_dependences.ll
## Purpose
regresses invariant-load hoisting in the presence of complicated scalar and memory dependences. The file comments add: void f(int *restrict A, int *restrict V, int *restrict U, int *restrict UB,
Additional source notes captured from the test comments:
- int *restrict LB) {
- for (int i = 0; i < 100; i++) {
- int j = /* invariant load */ *LB;
- do {

## Important APIs/Data Structures
- IR entry points: `@f(ptr noalias %A, ptr noalias %V, ptr noalias %U, ptr noalias %UBptr, ptr noalias %LBptr)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body`, `Stmt_do_cond`, `Stmt_if_then`, `Stmt_if_else`, memory references `MemRef_LBptr`, `MemRef_UBptr`, `MemRef_V`, `MemRef_U`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 11 loads, 2 stores, 0 calls, 2 phi nodes, and 10 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `do.body`, `if.then`, `if.else`, `if.end`, `do.cond`, `do.end`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.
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
  - `[LB, UB] -> { Stmt_for_body[i0] -> MemRef_LBptr[0] };`
  - `Execution Context: [LB, UB] -> {  :  }`
  - `[LB, UB] -> { Stmt_do_cond[i0, i1] -> MemRef_UBptr[0] };`
  - `[LB, UB] -> { Stmt_if_then[i0, i1] -> MemRef_V[0] };`
  - `... 4 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
