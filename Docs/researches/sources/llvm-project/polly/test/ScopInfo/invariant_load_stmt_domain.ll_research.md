# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_stmt_domain.ll
## Purpose
checks statement domains for invariant loads under conditional execution. The file comments add: This test case verifies that the statement domain of the invariant access
Additional source notes captured from the test comments:
- is the universe. In earlier versions of Polly, we accidentally computed an
- empty access domain which resulted in invariant accesses not being executed
- and consequently undef values being used.

## Important APIs/Data Structures
- IR entry points: `@foo(ptr %a, ptr noalias %B)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_loop_next`, `Stmt_loop`, memory references `MemRef_a`, `MemRef_val__phi`, `MemRef_B`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 2 loads, 1 stores, 0 calls, 2 phi nodes, and 3 branches.

## Control Flow
The function-level CFG uses labels `entry`, `loop`, `loop.next`, `ret`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked, invalid-context handling is checked, assumed context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses: {`
  - `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`
  - `{ Stmt_loop_next[i0] -> MemRef_a[1] };`
  - `Execution Context: {  :  }`
  - `}`
  - `Context:`
  - `... 19 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
