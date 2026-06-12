# Research: sources/llvm-project/polly/test/ScopInfo/modulo_zext_2.ll
## Purpose
checks modulo expressions involving zero-extension and their affine representation. The file comments add: void f(int *A, int N) {
Additional source notes captured from the test comments:
- for (int i = 0; i < N; i++) {
- if (i & 1)
- A[i]++;
- }

## Important APIs/Data Structures
- IR entry points: `@f(ptr %A, i32 %N)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_if_then`, memory references `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 1 loads, 1 stores, 0 calls, 1 phi nodes, and 6 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `if.then`, `if.end`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, statement domains are checked, schedule positions are checked, read accesses are checked, must-write accesses are checked, reduction classification is checked, SCoP parameter context is checked, invalid-context handling is checked, assumed context is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Assumed Context:`
  - `[N] -> {  :  }`
  - `Invalid Context:`
  - `[N] -> {  : false }`
  - `p0: %N`
  - `Statements {`
  - `... 9 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
