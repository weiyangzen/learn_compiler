# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_zext_parameter-2.ll
## Purpose
checks zero-extended invariant-load parameters and their context constraints. The file comments add: Stress test for the code generation of invariant accesses.
Additional source notes captured from the test comments:
- void f(int *I0, int *I1, int *I2, int *V, long p0, long p1, long p2, long p3) {
- *V = *I1;
- for (int i = 0; i < 1000; i++) {
- long n0 = p0 * *I1 + p1 * *I1;

## Important APIs/Data Structures
- IR entry points: `@f(ptr %I0, ptr %I1, ptr %I2, ptr %V, i64 %p0, i64 %p1, i64 %p2, i64 %p3)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 13 loads, 4 stores, 0 calls, 2 phi nodes, and 9 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `do.body`, `if.then`, `if.end`, `do.cond`, `do.end`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`, `-passes=polly<no-default-opts>`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -scalar-evolution-max-value-compare-depth=3 '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly -scalar-evolution-max-value-compare-depth=3 '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -disable-output < %s`
- Representative CHECK expectations:
  - `p0: ((sext i32 %tmp6 to i64) * %p1)`
  - `p1: ((sext i32 %tmp3 to i64) * (sext i32 %tmp8 to i64) * (%p0 + %p1) * %p3)`
  - `p2: ((sext i32 %tmp3 to i64) * (%p0 + %p1))`
  - `p3: ((sext i32 %tmp5 to i64) * %p0)`
  - `p4: ((sext i32 %tmp7 to i64) * %p2)`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
