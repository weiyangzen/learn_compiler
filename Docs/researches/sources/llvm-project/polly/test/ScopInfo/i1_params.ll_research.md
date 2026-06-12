# Research: sources/llvm-project/polly/test/ScopInfo/i1_params.ll
## Purpose
checks how signed and unsigned one-bit parameters are modeled in SCoP parameter contexts and memory subscripts. The file comments add: Check that both a signed as well as an unsigned extended i1 parameter
Additional source notes captured from the test comments:
- is represented correctly.
- void f(signed i1 p0, unsigned i1 p1, int *A) {
- for (int i = 0; i < 100; i++)
- A[i + p0] = A[i + p1];

## Important APIs/Data Structures
- IR entry points: `@f(i1 %p0, i1 %p1, ptr %A)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body`, memory references `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, integer casts.
- Operation counts in the source IR: 1 loads, 1 stores, 0 calls, 1 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, must-write accesses are checked, reduction classification is checked, SCoP parameter context is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Context:`
  - `[p1, p0] -> {  : -1 <= p1 <= 0 and -1 <= p0 <= 0 }`
  - `ReadAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[p1, p0] -> { Stmt_for_body[i0] -> MemRef_A[1 + i0] : p1 = -1; Stmt_for_body[i0] -> MemRef_A[i0] : p1 = 0 };`
  - `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[p1, p0] -> { Stmt_for_body[i0] -> MemRef_A[p0 + i0] };`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
