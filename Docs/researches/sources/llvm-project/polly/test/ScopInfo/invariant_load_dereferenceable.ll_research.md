# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_dereferenceable.ll
## Purpose
checks how dereferenceable pointer attributes affect invariant-load validity.

## Important APIs/Data Structures
- IR entry points: `@foo_dereferanceable(ptr %A, ptr %B, ptr dereferenceable(8)`, `@foo_undereferanceable(ptr %A, ptr %B, ptr %sizeA_ptr)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body_j__TO__for_latch_j`, memory references `MemRef_sizeA_ptr`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loads, stores, GEP address arithmetic, integer casts, dereferenceability attributes.
- Operation counts in the source IR: 3 loads, 2 stores, 0 calls, 4 phi nodes, and 16 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.i`, `for.body.i`, `for.j`, `for.body.j`, `stmt`, `for.latch.j`, `for.latch.i`, `exit`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<detect`, `-polly-print-detect`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, may-write accesses are checked, reduction classification is checked, invariant access reporting is checked, execution context constraints are checked, SCoP parameter context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<detect;scops>' -polly-print-detect -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Function: foo_undereferanceable`
  - `Function: foo_dereferanceable`
  - `Invariant Accesses: {`
  - `ReadAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[sizeA] -> { Stmt_for_body_j__TO__for_latch_j[i0, i1] -> MemRef_sizeA_ptr[0] };`
  - `Execution Context: [sizeA] -> {  :  }`
  - `... 3 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
