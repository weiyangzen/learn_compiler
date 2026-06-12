# Research: sources/llvm-project/polly/test/ScopInfo/licm_potential_store_mssa.ll
## Purpose
checks conservative modeling of potential stores for LICM-sensitive memory behavior. The file comments add: void foo(int n, float A[static const restrict n], float x) {
Additional source notes captured from the test comments:
- //      (0)
- for (int i = 0; i < 5; i += 1) {
- for (int j = 0; j < n; j += 1) {
- x = 7; // (1)

## Important APIs/Data Structures
- IR entry points: `@foo(i32 %n, ptr noalias nonnull %A, float %x)`.
- Declared/called helpers: `llvm.smax.i32`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, noalias inputs.
- Operation counts in the source IR: 0 loads, 1 stores, 1 calls, 6 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond.1.preheader`, `for.cond.1`, `for.end`, `for.end.6`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<prepare`, `-polly-print-scops`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<prepare;scops>' -polly-print-scops -tailcallopt -disable-output < %s 2>&1 | FileCheck %s --check-prefix=LICM`
- No FileCheck expectations were found; validation is likely by command success/failure only.
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
