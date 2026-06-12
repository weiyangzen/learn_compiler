# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_distinct_parameter_valuations.ll
## Purpose
ensures different invariant parameter valuations are kept distinct in the SCoP context. The file comments add: Check that we do not consolidate the invariant loads to smp[order - 1] and
Additional source notes captured from the test comments:
- smp[order - 2] in the blocks %0 and %16. While they have the same pointer
- operand (SCEV) they do not have the same access relation due to the
- instantiation of "order" from their domain.
- ModuleID = '/home/johannes/Downloads/test_case.ll'

## Important APIs/Data Structures
- IR entry points: `@encode_residual_fixed(ptr %res, ptr %smp, i32 %n, i32 %order)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb1`, `Stmt_bb16`, memory references `MemRef_smp`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts, switches.
- Operation counts in the source IR: 6 loads, 2 stores, 0 calls, 4 phi nodes, and 12 branches.

## Control Flow
The function-level CFG uses labels `bb`, `.split`, `bb1`, `.lr.ph`, `bb12`, `bb16`, `.lr.ph5`, `bb28`, `..loopexit_crit_edge`, `.loopexit`, `..loopexit2_crit_edge`, `.loopexit2`, `bb32`, `bb36`, `... 1 more`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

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
  - `ReadAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[order, n] -> { Stmt_bb1[] -> MemRef_smp[1] };`
  - `Execution Context: [order, n] -> {  : order = 2 }`
  - `[order, n] -> { Stmt_bb1[] -> MemRef_smp[0] };`
  - `[order, n] -> { Stmt_bb16[] -> MemRef_smp[2] };`
  - `... 3 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
