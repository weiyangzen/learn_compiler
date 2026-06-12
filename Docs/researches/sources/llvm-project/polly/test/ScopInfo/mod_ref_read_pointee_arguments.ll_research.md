# Research: sources/llvm-project/polly/test/ScopInfo/mod_ref_read_pointee_arguments.ll
## Purpose
checks readonly mod/ref behavior for pointee arguments. The file comments add: Verify that we model the read access of the gcread intrinsic
Additional source notes captured from the test comments:
- correctly, thus that A is read by it but B is not.
- void jd(int *restirct A, int *restrict B) {
- char **dummyloc;
- for (int i = 0; i < 1024; i++) {

## Important APIs/Data Structures
- IR entry points: `@jd(ptr noalias %A, ptr noalias %B)`.
- Declared/called helpers: `f`.
- Polly-facing structures in checked output: statements `Stmt_for_body`, memory references `MemRef_A`, `MemRef_dummyloc`, `MemRef_B`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs, readonly/readnone calls.
- Operation counts in the source IR: 1 loads, 2 stores, 1 calls, 1 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `entry.split`, `for.body`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-aa-pipeline=basic-aa`, `-polly-stmt-granularity=bb`, `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-allow-modref-calls`, `-disable-output`, `-passes=polly<no-default-opts>`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked.
- The mod/ref result for calls controls whether Polly models pointer arguments as read-only, written, or escaping memory.

## Risks
- Incorrect call mod/ref attributes would make ScopInfo miss may-writes or invent reads around opaque calls.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-modref-calls -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly<no-default-opts>' -disable-output -polly-allow-modref-calls < %s`
- Representative CHECK expectations:
  - `Stmt_for_body`
  - `Domain :=`
  - `{ Stmt_for_body[i0] : 0 <= i0 <= 1023 };`
  - `Schedule :=`
  - `{ Stmt_for_body[i0] -> [i0] };`
  - `ReadAccess := [Reduction Type: NONE]`
  - `... 5 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
