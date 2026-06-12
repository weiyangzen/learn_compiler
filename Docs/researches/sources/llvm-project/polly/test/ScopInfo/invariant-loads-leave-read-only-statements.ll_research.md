# Research: sources/llvm-project/polly/test/ScopInfo/invariant-loads-leave-read-only-statements.ll
## Purpose
ensures invariant-load hoisting does not delete statements that remain semantically read-only.

## Important APIs/Data Structures
- IR entry points: `@julia_gemm_22583(ptr, ptr %tmp1, i32)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_L_4`, memory references `MemRef_tmp19`, `MemRef_tmp5`, `MemRef_tmp12`.
- IR features exercised: phi nodes, conditional branches, loads, stores, GEP address arithmetic, pointer casts, selects.
- Operation counts in the source IR: 14 loads, 1 stores, 0 calls, 3 phi nodes, and 13 branches.

## Control Flow
The function-level CFG uses labels `top`, `top.split`, `L.preheader`, `L`, `L.2.preheader`, `L.2`, `L.4.preheader`, `L.4`, `L.7.loopexit`, `L.7`, `L.9.loopexit`, `L.9`, `L.11.loopexit`, `L.11`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`, `-passes=polly<no-default-opts>`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- Pointer/integer casts can hide aliasing facts and produce unsound affine memory references if treated as ordinary arithmetic.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_L_4`
  - `Domain :=`
  - `[tmp8, tmp22, tmp15] -> { Stmt_L_4[i0, i1, i2] : 0 <= i0 < tmp8 and 0 <= i1 < tmp8 and 0 <= i2 < tmp8 };`
  - `Schedule :=`
  - `[tmp8, tmp22, tmp15] -> { Stmt_L_4[i0, i1, i2] -> [i0, i1, i2] };`
  - `... 6 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
