# Research: sources/llvm-project/polly/test/ScopInfo/licm_reduction_nested.ll
## Purpose
checks nested-loop reduction recognition around LICM-sensitive accesses. The file comments add: Even ScopDetection fails here after LICM because of PHI in exit node.
Additional source notes captured from the test comments:
- void foo(unsigned long *restrict A, unsigned long *restrict B,
- unsigned long j) {
- for (unsigned long i = 0; i < 100; i++)
- for (unsigned long k = 0; k < 100; k++)

## Important APIs/Data Structures
- IR entry points: `@foo(ptr noalias %A, ptr noalias %B, i64 %j)`.
- Declared/called helpers: none observed in the file.
- Polly-facing structures in checked output: statements `Stmt_for_body_3`, memory references `MemRef_B`, `MemRef_A`.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, loads, stores, GEP address arithmetic, noalias inputs.
- Operation counts in the source IR: 2 loads, 1 stores, 0 calls, 2 phi nodes, and 8 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.3`, `for.inc`, `for.end`, `for.inc.6`, `for.end.8`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 2 command(s), using FileCheck, opt.
- Notable options: `-aa-pipeline=basic-aa`, `-passes=polly-custom<prepare`, `-polly-print-scops`, `-disable-output`.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts: statement blocks are printed, read accesses are checked, must-write accesses are checked, reduction classification is checked.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -aa-pipeline=basic-aa -loop-rotate -indvars       '-passes=polly-custom<prepare;scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
  - `opt %loadNPMPolly -aa-pipeline=basic-aa -loop-rotate -indvars -licm '-passes=polly-custom<prepare;scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Statements {`
  - `Stmt_for_body_3`
  - `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`
  - `[j] -> { Stmt_for_body_3[i0, i1] -> MemRef_B[i0 + i1] };`
  - `ReadAccess :=       [Reduction Type: +] [Scalar: 0]`
  - `[j] -> { Stmt_for_body_3[i0, i1] -> MemRef_A[j] };`
  - `... 2 more`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
