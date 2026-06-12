# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_canonicalize_array_baseptrs_5.ll
## Purpose
regresses canonicalization of array base pointers around invariant loads. The file comments add: Verify that nested arrays with invariant base pointers are handled correctly.
Additional source notes captured from the test comments:
- Specifically, we currently do not canonicalize arrays where some accesses are
- hoisted as invariant loads. If we would, we need to update the access function
- of the invariant loads as well. However, as this is not a very common
- situation, we leave this for now to avoid further complexity increases.

## Important APIs/Data Structures
- IR entry points: `@foo(ptr %A, ptr %B)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_body2`, `Stmt_body1`, memory references `MemRef_A`, `MemRef_baseA1`, `MemRef_B`, `MemRef_baseA2`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 6 loads, 3 stores, 0 calls, 1 phi nodes, and 6 branches.

## Control Flow
The function-level CFG uses labels `start`, `loop`, `body1`, `body2`, `body3`, `latch`, `exit`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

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
  - `{ Stmt_body2[i0] -> MemRef_A[0] };`
  - `Execution Context: {  :  }`
  - `{ Stmt_body1[i0] -> MemRef_baseA1[0] };`
  - `}`
  - `... 13 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
