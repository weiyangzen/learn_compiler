# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_branch_condition.ll
## Purpose
checks an invariant load used in branch control and its execution-context assumptions.

## Important APIs/Data Structures
- IR entry points: `@foo(ptr %ptr, ptr %X)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_next`, `Stmt_a`, `Stmt_loop`, memory references `MemRef_ptr`, `MemRef_X`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores.
- Operation counts in the source IR: 2 loads, 2 stores, 0 calls, 1 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `next`, `a`, `loop`, `merge`, `exit`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`, `-polly-invariant-load-hoisting`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Invariant Accesses: {`
  - `ReadAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[val] -> { Stmt_next[] -> MemRef_ptr[0] };`
  - `Execution Context: [val] -> {  :  }`
  - `}`
  - `Statements {`
  - `... 11 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
