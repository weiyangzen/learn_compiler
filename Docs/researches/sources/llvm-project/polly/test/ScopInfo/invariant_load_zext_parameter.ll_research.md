# Research: sources/llvm-project/polly/test/ScopInfo/invariant_load_zext_parameter.ll
## Purpose
checks zero-extended invariant-load parameters and their context constraints. The file comments add: void f(int *I0, int *I1, int *V) {
Additional source notes captured from the test comments:
- for (int i = 0; i < 1000; i++) {
- if ((long)(*I0) == 0)
- V[i] += *I1;
- }

## Important APIs/Data Structures
- IR entry points: `@f(ptr %I0, ptr %I1, ptr %V)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_if_then`, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 11 loads, 3 stores, 0 calls, 1 phi nodes, and 8 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `if.then`, `if.end`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`, `-passes=polly<no-default-opts>`, `-S`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement domains are checked, SCoP parameter context is checked, invalid-context handling is checked, assumed context is checked.
- The main integration surface is invariant-load discovery, required execution contexts, and the way hoisted values become parameters or memory accesses in later Polly phases.

## Risks
- Over-hoisting an invariant load can make Polly assume a value is available on paths where the load is not executed.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true -S < %s 2>&1 | FileCheck %s --check-prefix=CODEGEN`
- Representative CHECK expectations:
  - `Assumed Context:`
  - `[loadI0] -> {  :  }`
  - `Invalid Context:`
  - `[loadI0] -> {  : loadI0 < 0 }`
  - `p0: %loadI0`
  - `Stmt_if_then`
  - `... 2 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
