# Research: sources/llvm-project/polly/test/ScopInfo/loop_affine_bound_1.ll
## Purpose
checks affine loop-bound extraction from induction variables and parameters. The file comments add: void f(long a[][128], long N, long M) {
Additional source notes captured from the test comments:
- long i, j;
- for (j = 0; j < (4*N + 7*M +3); ++j)
- for (i = j; i < (5*N + 2); ++i)
- ...

## Important APIs/Data Structures
- IR entry points: `@f(ptr nocapture %a, i64 %N, i64 %M)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb1`, memory references `MemRef_a`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, GEP address arithmetic.
- Operation counts in the source IR: 0 loads, 1 stores, 0 calls, 2 phi nodes, and 5 branches.

## Control Flow
The function-level CFG uses labels `entry`, `bb1`, `bb3`, `bb.nph8`, `bb2.preheader`, `return`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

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
  - `[N, M] -> { Stmt_bb1[i0, i1] : 0 <= i0 <= 2 + 4N + 7M and 0 <= i1 <= 1 + 5N - i0; Stmt_bb1[0, i1] : 7M <= -3 - 4N and 0 <= i1 <= 1 + 5N };`
  - `... 5 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
