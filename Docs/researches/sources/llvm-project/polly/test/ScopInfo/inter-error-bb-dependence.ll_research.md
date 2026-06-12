# Research: sources/llvm-project/polly/test/ScopInfo/inter-error-bb-dependence.ll
## Purpose
covers scalar dependences that cross error-block or exceptional-looking control-flow boundaries. The file comments add: Error statements (%bb33) do not require their uses to be verified.
Additional source notes captured from the test comments:
- In this case it uses %tmp32 from %bb31 which is not available because
- %bb31 is an error statement as well.

## Important APIs/Data Structures
- IR entry points: `@func(i32 %tmp3, i32 %tmp7, i32 %tmp17, i32 %tmp26, i32 %tmp19)`.
- Declared/called helpers: `widget`, `quux`.
- Polly-facing structures in checked output: statements none observed in the file, memory references none observed in the file.
- IR features exercised: conditional branches, unreachable/error paths, noalias inputs.
- Operation counts in the source IR: 0 loads, 0 stores, 2 calls, 0 phi nodes, and 7 branches.

## Control Flow
The function-level CFG uses labels `bb`, `bb2`, `bb5`, `bb16`, `bb25`, `bb31`, `bb33`, `bb36`. Conditional control flow is part of the regression surface, so ScopInfo must attach domains and execution contexts to the correct branch-dependent statements. Error or unreachable-style blocks are intentionally present and must not create bogus dependences or invalid schedules. 

## Dependencies
- Test harness dependencies: LLVM `opt`, Polly's `%loadNPMPolly` plugin substitution, and `FileCheck` via lit RUN lines.
- RUN coverage: 1 command(s), using FileCheck, opt.
- Notable options: `-passes=polly-custom<scops>`, `-polly-print-scops`, `-disable-output`.
- External declarations/calls are deliberately small and local to the test; their attributes drive mod/ref or intrinsic classification.

## Integration Points
- Integrates with Polly ScopInfo analysis printing (`polly-custom<scops>` / `polly-print-scops`) and validates the textual SCoP model rather than generated code.
- FileCheck asserts selected analysis text, usually enough to pin the intended SCoP acceptance or rejection behavior.

## Risks
- The main risk is analysis drift: SCoP domains, access relations, or printed statement names can change without changing the IR semantics.

## Test/Build Signals
- Lit RUN lines:
  - `opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 > /dev/null | FileCheck %s`
- Representative CHECK expectations:
  - `SCoP begins here.`
  - `Low complexity assumption:       {  : false }`
  - `SCoP ends here but was dismissed.`
- A useful local validation target is the individual lit test for this `.ll` file, or directly replaying the listed `opt` command in an LLVM/Polly build tree.
