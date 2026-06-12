# Research: sources/llvm-project/polly/test/ScopInfo/loop_carry.ll
## Purpose
checks loop-carried scalar or memory dependences in SCoP access modeling. The file comments add: long f(long a[], long n) {
Additional source notes captured from the test comments:
- long i, k;
- k = 1;
- for (i = 1; i < n; ++i) {
- a[i] = k * a[i - 1];

## Important APIs/Data Structures
- IR entry points: `@f(ptr nocapture %a, i64 %n)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_bb`, memory references `MemRef_tmp1__phi`, `MemRef_k_05__phi`, `MemRef_a`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic.
- Operation counts in the source IR: 3 loads, 1 stores, 0 calls, 3 phi nodes, and 3 branches.

## Control Flow
The function-level CFG uses labels `entry`, `bb.nph`, `bb`, `bb2`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-aa-pipeline=basic-aa`, `-polly-stmt-granularity=bb`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_bb`
  - `Domain :=`
  - `[n] -> { Stmt_bb[i0] : 0 <= i0 <= -2 + n };`
  - `Schedule :=`
  - `[n] -> { Stmt_bb[i0] -> [i0] };`
  - `... 10 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
