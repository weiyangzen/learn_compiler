# Research: sources/llvm-project/polly/test/ScopInfo/int2ptr_ptr2int_2.ll
## Purpose
exercises pointer-to-integer and integer-to-pointer casts inside memory-access modeling. The file comments add: void f(long *A, long *B, long *ptr, long val) {
Additional source notes captured from the test comments:
- for (long i = 0; i < 100; i++) {
- long ptrV = ((long)(ptr + 1)) + 1;
- long valP = (long)(((long *)(val + 1)) + 1);
- A[ptrV] += B[valP];

## Important APIs/Data Structures
- IR entry points: `@f(ptr %A, ptr %B, ptr %ptr, i16 %val)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body`, memory references `MemRef_B`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, pointer casts, noalias inputs.
- Operation counts in the source IR: 5 loads, 2 stores, 0 calls, 1 phi nodes, and 6 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt, invariant-load hoisting enabled.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-invariant-load-hoisting=true`, `-disable-output`, `-S`, `-passes=polly<no-default-opts>`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: read accesses are checked, must-write accesses are checked, reduction classification is checked, execution context constraints are checked, SCoP parameter context is checked.

## Risks
- Pointer/integer casts can hide aliasing facts and produce unsound affine memory references if treated as ordinary arithmetic.
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s --check-prefix=IR`
- Representative CHECK expectations:
  - `ReadAccess :=  [Reduction Type: NONE] [Scalar: 0]`
  - `[val, ptr] -> { Stmt_for_body[i0] -> MemRef_B[9 + val] };`
  - `Execution Context: [val, ptr] -> {  : -4097 <= val <= 4086 }`
  - `ReadAccess :=  [Reduction Type: +] [Scalar: 0]`
  - `[val, ptr] -> { Stmt_for_body[i0] -> MemRef_A[9 + ptr] };`
  - `MustWriteAccess :=  [Reduction Type: +] [Scalar: 0]`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
