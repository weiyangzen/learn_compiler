# Research: sources/llvm-project/polly/test/ScopInfo/loop_affine_bound_2.ll
## Purpose
checks affine loop-bound extraction from induction variables and parameters. The file comments add: void f(long a[][128], long N, long M) {
Additional source notes captured from the test comments:
- long i, j;
- for (j = 0; j < (4*N + 7*M +3); ++j)
- for (i = (7*j + 6*M -9); i < (3*j + 5*N + 2) ; ++i)
- a[i][j] = 0;

## Important APIs/Data Structures
- IR entry points: `@f(ptr nocapture %a, i64 %N, i64 %M)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb1`, memory references `MemRef_a`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, GEP address arithmetic.
- Operation counts in the source IR: 0 loads, 1 stores, 0 calls, 2 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `bb.nph8`, `bb`, `bb1`, `bb3`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, must-write accesses are checked, reduction classification is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `p0: %N`
  - `p1: %M`
  - `Statements {`
  - `Stmt_bb1`
  - `Domain :=`
  - `[N, M] -> { Stmt_bb1[i0, i1] : 0 <= i0 <= 2 + 4N + 7M and 0 <= i1 <= 10 + 5N - 6M - 4i0 };`
  - `... 5 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
