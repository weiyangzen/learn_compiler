# Research: sources/llvm-project/polly/test/ScopInfo/intrinsics.ll
## Purpose
verifies ScopInfo treatment of LLVM intrinsic calls in a loop body. The file comments add: Verify that we remove the ignored intrinsics from the instruction list.
Additional source notes captured from the test comments:
- int A[1024];
- void func() {
- for (int i = 0; i < 1024; i++)
- A[i] = i;

## Important APIs/Data Structures
- IR entry points: `@fun()`.
- Declared/called helpers: `llvm.donothing`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: phi nodes, conditional branches, loops/induction updates, stores, GEP address arithmetic, integer casts, readonly/readnone calls.
- Operation counts in the source IR: 0 loads, 2 stores, 1 calls, 1 phi nodes, and 4 branches.

## Control Flow
The function-level CFG uses labels `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`. The central path is loop-shaped: an entry/header block establishes induction values, body blocks perform memory or scalar work, and latch/exit blocks close the domain that Polly prints. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. PHI values connect loop-carried or cross-block data and are a key source of scalar reads/writes in the printed SCoP. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt, instruction-list printing.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-polly-print-instructions`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- PHI modeling is fragile because values may be both loop-carried scalars and statement-local temporaries.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-print-instructions -disable-output < %s 2>&1 | FileCheck %s`
- Representative CHECK expectations:
  - `Instructions {`
  - `store i32 %i.0, ptr %arrayidx, align 4`
  - `}`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
